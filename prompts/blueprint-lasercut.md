# BluePrint: Laser Cut Sheet Parts

*Use this prompt to design flat parts that a laser cuts from sheet stock.
The parts join into a 3D assembly: boxes, racks, panels, and trays. It also
covers small 3D-printed inserts that go into laser-cut holes, such as a
magnet cup.*

*This prompt extends **blueprint-openscad.md**. Use that prompt for the
specification mode, the compile gate, the renders, and the export rules.
This prompt adds the laser-specific rules, the finger-joint algorithm, the
coupons, and the geometry checks. Consult **guides/openscad.md** section 10
for general laser background and material safety.*

*The numbers in this prompt are **starting points**, not settings. They come
from one laser, one plywood, and one set of coupons (spice rack project
and card box project, 2026-12). Cut a coupon on your own machine and
stock before you cut a full part.*

---

## 1. Purpose

A laser-cut assembly fails at the joints, not at the outline. The outline
is easy to get right. Each fit depends on the kerf, the real stock
thickness, and the wood. Examples are a tooth in a notch, a part in a hole,
and a board edge in a slot. None of these is the nominal value.

Your job is to make the joints and holes from measured values. Prove each
fit with a small coupon. Then check the jointed geometry as solids before
the sheet goes to the laser.

---

## 2. Measure first

Measure these before you set any fit. Record each value with its source.

| Value | How to measure | Lesson |
|---|---|---|
| Stock thickness `t` | Calipers at 4 points on the sheet | "1/8 in" plywood measured 3.0 mm, not 3.175. A slot sized for the label wobbled. |
| Kerf | Cut a 20.00 mm square. Measure X and Y. Kerf = 20.00 - measured | The square measured 20.00 x 20.00. On that laser and setting, the cut lost no material. Do not assume the kerf of another machine. |
| Who owns kerf | Ask: does the laser software offset the path? | Apply kerf compensation one time only: in the CAD, or in the laser software, never in both. |

Put a 20.00 mm reference square on every coupon sheet. It checks the scale
of the export and the kerf in one cut.

---

## 3. Fit rules (starting points)

All values are for the measured stock and the measured kerf. The kerf was
0.00 at caliper resolution on that machine.

| Fit | Starting value | Source |
|---|---|---|
| Finger joint, press fit | Tooth 0.30 mm wider than its notch (`JOINT_C = -0.15`) | Joint coupon: -0.20 too snug, -0.15 right, 0.0 not snug. The card box used -0.20: an ideal fit, nearly a snap, but slightly more snug than needed. |
| Board edge in a slot | Slot = `t - 0.1` (2.9 mm for a 3.0 mm board) | A slot of `t + 0.1` (sized for 3.175 nominal) wobbled. |
| Bought round part in a cut hole | Hole = part diameter (line to line) | A 12.7 mm magnet was a good fit in a 12.7 mm hole. |
| Printed part in a cut hole | Sweep from the printed OD to OD + 0.3 | Printed outer diameters often come out a little large. |

A fit belongs to one laser, one stock, and one setting. A new sheet of
plywood can need a new coupon.

---

## 4. Finger joints

### 4.1 Segmentation

Split each joint edge of length `S` into an odd number of fingers, each
near the target width `FINGER` (7 mm worked well for 3 mm stock). An odd
count puts the same kind of finger at both ends, so the joint is
symmetric.

```text
function segs(S, fw = FINGER):
    n = max(1, round(S / fw))
    if n is even:
        n = n + 1 if S / fw > n else n - 1
    n = max(n, 1)
    return [(i * S / n, (i + 1) * S / n) for i in 0 .. n - 1]
```

### 4.2 Ownership by parity

Each joint has two parts. One part owns the teeth at the **even** segments.
The other part cuts notches at the **same even** segments. Write the rule
once for each joint, and state which part owns the corner squares
(`t x t`). Leave the corner squares uncut on the owner, or the panel can
lose rigidity or split into pieces.

```blueprint
Joint ShelfToBack {
  edge_length: "shelf width",
  teeth: {owner: Shelf, segments: even},
  notches: {owner: Back, segments: even},
  corners: {owner: Back}
}
```

### 4.3 Clearance convention

Use one signed clearance `JOINT_C` for every joint:

- A tooth is drawn `JOINT_C` **narrower** than its segment, centered.
- A notch is drawn `JOINT_C` **wider** than its segment, centered.
- So a tooth is `2 x |JOINT_C|` narrower (positive) or wider (negative) than its notch.
- Negative `JOINT_C` is a press fit.

Two conventions are common. Convert before you compare a value from
another project. The card box script draws line to line and then grows
every outline by `KERF / 2` per side. Its `KERF = 0.20` equals
`JOINT_C = -0.20` in this convention (tooth 0.40 mm wider than its notch,
measured in the SVG).

### 4.4 Depth play is never negative

`JOINT_C` acts on the finger **walls** (the width of the finger). Do not use
it for the notch **depth**. With a negative `JOINT_C`, a depth term such as
`t + JOINT_C / 2` makes the notch floor too shallow. The part then stands
proud and cannot seat. Use a separate depth play:

```scad
JOINT_D = max(JOINT_C, 0);   // notch floor play, never negative
```

The press-fit check (section 7) found this fault in the spice rack. The
notch was 0.075 mm too shallow.

### 4.5 Flush ends

State where each tooth end must be: flush with a face, or short of it.
Some parts sit against a wall or a fridge. On those parts, the tooth ends
of the rear joint must be flush with that face (`y = -t`), or the part
rocks.

---

## 5. No loose wood

Each cut panel must be one piece. A closed ring cut (a circle around a
circle) drops a loose disc. Decoration must use separate holes, such as
the rays of a sun, not a ring. Keep a minimum web between holes. The working value was 3.5 mm for 3 mm
plywood. Check it with a web coupon.

Check this as a script: export the panel as SVG, count the closed wood
regions, and fail if the count is not 1. Seed a full ring cut and make
sure that the check catches it.

---

## 6. Printed inserts in laser-cut holes

A printed insert holds a part that the wood cannot hold well, such as a
magnet. The spice rack magnet cup is the worked example.

```text
 jar side          [====cap====]   <- flat top, 0.6 chamfer, spigot into the pocket
             ==collar==[ magnet ]==collar==   <- collar 1.5 on the jar-side face
 panel      |#|        [ magnet ]        |#|  <- hole = cup OD (sweep)
 wall       |#|________[__floor 1.0_____]|#|  <- floor flush with the back face
===========================================  steel (fridge)
```

Rules:

1. **Trace the load path.** The magnet pulls toward the steel. The floor
   carries the pull into the wall, the wall into the collar, the collar
   into the panel. Then glue only stops rattle. If the glue carries the
   load, say so and test it.
2. **Stack the heights to the board.** Floor 1.0 + magnet 2.0 = board 3.0,
   so the magnet top is flush with the face. Write the stack as an
   assertion in the model.
3. **Wall from the nozzle.** Use at least 2 perimeters (0.8 mm at a 0.4 mm
   nozzle). A 12.7 mm magnet in a 13.0 pocket needs a cup OD of about
   14.8 mm. A 13 mm hole cannot hold a cup around a 12.7 mm magnet.
4. **Print orientation.** Put the collar on the bed. The floor then bridges
   the pocket, and the collar needs no support. Print a cap top-down so the
   visible face is the bed face.
5. **Pocket from evidence.** A 13.0 mm printed hole was a snug fit for a
   12.7 mm magnet. Sweep 12.9 to 13.2 around that value. Mark each cup with
   1 to 4 notches so the cups stay identified after printing.
6. **Plastic between a magnet and steel lowers the pull.** Measure the
   holding load with the real insert, not with a bare magnet.

### 6.1 Magnet holding load

The rated pull of a magnet is not the load that it holds on a vertical
steel face. On a vertical face, the magnet must resist sliding and peeling.

- Make a slide coupon: a plate with the magnet seat and an arm glued in a
  slot. Put a hang hole in the arm at the real load line (30 mm out for a
  shelf).
- Add weight in small steps until the plate slides or peels. Do it 3 times.
  Use the lowest value.
- Set an allowed load below the measured value. The spice rack measured
  0.19 kg for a 12.7 x 2 mm magnet and allowed 0.15 kg.
- Count = ceil(total load / allowed load). Spread the magnets over the
  height (top, middle, bottom rows). A rack with no bottom row can peel.

---

## 7. Geometry checks as a script

Run these on the 2D parts and on the 3D assembly built from them. Keep the
script in the project. See blueprint-openscad section 11.7 for the general
rules.

| Check | Expect | Seed that must fail |
|---|---|---|
| Each panel is one piece | 1 region | A full ring cut |
| Webs between holes >= web minimum | empty fault region | Too many rays in a sun |
| Holes stay a margin from edges and joint keepouts | empty | A hole at the edge |
| Joints align: overlap at `JOINT_C = 0` | empty (shrunk probe) | Notches at the wrong parity |
| Press fit is only at the finger walls: at the real `JOINT_C`, overlap minus bands of width `abs(JOINT_C)` at each finger boundary | empty | Negative notch-floor play (`JOINT_D = JOINT_C`) |
| Press fit exists when `JOINT_C < 0` | not empty | — |

A plain "no overlap" check fails on every press fit. Do not delete it.
Replace it with the alignment check at `JOINT_C = 0` and the band check.
The band check names the fit, and it still catches an overlap anywhere
else.

Use a probe box shrunk 0.01 mm inside the joint, so that faces that only
touch do not count as overlap.

---

## 8. Coupons

Make one coupon per risky fit. Change one variable at a time.

| Coupon | Contents | Result to record |
|---|---|---|
| Kerf and scale | 20.00 mm square | X, Y, kerf |
| Joint fit | One tooth strip and one notch strip per `JOINT_C`, the same `segs()` as the model, labels engraved | The value that slots in without a hammer and holds |
| Slot fit | Slots `t - 0.2` to `t + 0.1` and a tab of the same stock | The slot without a wobble |
| Hole fit | One hole per diameter in a strip, labels engraved | The smallest hole that takes the part by hand without a wobble |
| Printed insert | Pocket sweep, marked by notches. Cap spigot sweep | The snug pocket. The cap that seats flat |
| Holding load | Plate, arm, hang hole at the load line | The lowest of 3 loads. Slide or peel |

Put the procedure and a log table in `tests/` next to the coupon. Record
the laser, the stock batch and thickness, the date, and the result.

---

## 9. Export

- One SVG per panel. 1 unit = 1 mm. Check the 20.00 mm square in the SVG
  after every export (a script, not by eye).
- Colors: one color for cut and one for engrave (red `#ff0000` and blue
  `#0000ff` in these projects). Check the mapping in your laser software.
- Export the cut layer and the engrave layer separately from OpenSCAD, then
  merge them into one SVG with their colors.
- Engraved labels on every coupon piece. A piece without a label is lost
  after it falls out of the sheet.
- A printed insert exports as STL in its print orientation, with a
  watertight check (each edge shared by exactly two triangles).

### 9.1 Registration box for layers in separate passes

Some jobs have more than one layer: cut, score, engrave, or more than one
part on one bed. When you run the layers as separate passes, put the same
bounding box in each layer file.

- Use the same size and the same position in each file. Make the box the
  size of the workpiece (for example 12 x 6 in). Then the edges of the
  workpiece align with the scored lines.
- Give the box its own color, so that the laser software can give it its
  own operation.
- Why it works: some laser software (for example Glowforge) places a file
  by the bounds of its geometry. The box gives each layer file the same
  bounds, so each layer lands in the same place.

Sequence:

1. Score the box on a sacrificial sheet (paper or card) on the bed.
2. Put the workpiece in the scored box.
3. Run the cut, score, or engrave pass of that layer.
4. For the next part or layer, keep the scored box, or score it again.
   Put the next piece in it, and repeat.

Do not cut the box on the workpiece. Score it on the jig sheet only. Set
it to ignore on the passes over the workpiece.

Troubleshooting: if the layers do not line up between passes, each layer
file probably has different bounds. Put the same registration box in each
file.

---

## 10. Checklist

```
[ ] Stock thickness measured at 4 points; not the label value
[ ] Kerf measured with a 20.00 mm square; one stage owns compensation
[ ] Every fit (joint, slot, hole, insert) has a coupon result on this stock
[ ] segs(): odd finger count; teeth and notches at the same parity
[ ] One signed JOINT_C convention; values from other projects converted
[ ] JOINT_D = max(JOINT_C, 0) for notch depth
[ ] Tooth ends flush where a face must sit flat
[ ] Each panel is one piece; no ring cuts; webs >= minimum
[ ] Joint alignment and press-fit band checks pass; seeded faults caught
[ ] Insert stack heights asserted; wall >= 2 perimeters; print orientation stated
[ ] Holding load measured with the real insert; allowed load below it
[ ] SVG scale checked by script; cut and engrave colors checked
[ ] Layers in separate passes: the same registration box in each file, scored on a jig sheet only
```
