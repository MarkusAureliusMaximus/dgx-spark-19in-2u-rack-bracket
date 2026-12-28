# DGX Spark 19-inch 2U rack bracket

Printable 19-inch 2U rack bracket for an NVIDIA DGX Spark, revision **V5 joint_fans_v4_clearance**.

The Spark sits in the middle. Two 80 mm fans on the right blow intake air toward the Spark front grille, and the exhaust path leaves toward the back. The two chassis halves join with vertical sliding dovetails and two top splice plates.

This revision loosens the five female dovetail grooves on the right chassis to a constant **0.32 mm clearance per side**, the same at the seam and at the tips. On the previous set, the floor dovetails narrowed to about 0.08 mm per side at the tips. Only the right chassis changed.

The fit has not been confirmed from a finished print in this repository. Slide the halves together by hand first rather than forcing them. The wider grooves let the joined halves shift about 0.6 mm along the length before the dovetail sides touch, so put the splice plates on before handling the joined chassis.

This is design documentation for a test print, not a certified engineering package.

## Files

- `stl/` — the seven printable parts, plus the print notes
- `V5_joint_fans_v4_clearance_print_set.zip` — the same print set as one download
- `DGX_Spark_19in_2U_rack_bracket_V5_joint_fans_v4_engineering.pdf` — engineering notes: size, joint, clearance change, fan bay, wire path, hardware, assembly, and print orientation
- `images/` — overall view, seam dovetail, fan bay, and wire path

## Parts

| File | What it is |
| --- | --- |
| `stl/V5_chassis_left_19in.stl` | Left chassis half |
| `stl/V5_chassis_right_19in.stl` | Right chassis half, loosened dovetail grooves |
| `stl/V5_lid_left_sealed.stl` | Left cover |
| `stl/V5_lid_right_sealed.stl` | Right cover |
| `stl/V5_rear_cable_comb.stl` | Rear cable comb |
| `stl/V5_splice_plate_front.stl` | Front top splice plate |
| `stl/V5_splice_plate_rear.stl` | Rear top splice plate |

Designed for a Bambu Lab P2S (256 × 256 × 256 mm). Print notes, hardware, and orientation are in `stl/README_V5_joint_fans_v4_clearance_print.txt` and the PDF.

Fans called out in the notes are two bare 80 × 80 × 25 mm fans, such as Noctua NF-A8 5V PWM, without anti-vibration pads.
