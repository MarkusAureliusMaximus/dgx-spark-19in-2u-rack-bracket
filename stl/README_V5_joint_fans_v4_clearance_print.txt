DGX Spark 19-inch 2U Rack Bracket - V5 joint_fans_v4_clearance Print Set
==============================================================
REVISION joint_fans_v4_clearance (from joint_fans_v3)
- Only change: the five female dovetail grooves on the RIGHT chassis are loosened.
  In v3 the groove head width was set at the extended groove end (depth + 0.25 mm), so the
  groove flanks were slightly shallower than the male flanks and the side gap shrank toward
  the tongue tips. The groove flanks are now parallel to the male flanks, and the side gap is
  a constant 0.32 mm per side from the seam to the tip.
- Measured side clearance per side (Y), seam X=241.5 -> tip (0.15 mm before the male tip):
    Floor 1/2/3:  v3 0.197 -> 0.081 mm    v4 0.320 -> 0.320 mm
    Front wall:   v3 0.198 -> 0.137 mm    v4 0.320 -> 0.320 mm
    Rear wall:    v3 0.195 -> 0.102 mm    v4 0.320 -> 0.320 mm
  X clearance at the end of each tongue is unchanged at 0.25 mm.
- The v3 note "0.25 mm at X tip" was the gap at the END of the tongue along X, not the side gap.
- Left chassis, both covers, splice plates, and cable comb are byte-identical to v3.
- Because the grooves are wider, the seated halves can shift about 0.6 mm in X before the
  dovetail flanks engage (v3: under 0.2 mm). The dovetails still lock against pulling the
  halves apart in X; the top splice plates hold the final position.
- Thinnest remaining wall beside a groove: about 1.39 mm (rear wall groove to the rear wire
  trough, near the top). No groove breaks into a wall face, splice pocket, or wire trough.
Revises V5 assembly_supports_v2 to address seam bottom flex, the fragile 0.4 mm fan septum,
and fan wire routing to a USB power adapter / rear cable exit.
Designed for the Bambu Lab P2S (256 x 256 x 256 mm build plate).
All 7 STLs are watertight, 1 body each, <= 249.3 mm in every axis, 19-inch width (482.6 mm).

PARTS (in stl/)
1. V5_chassis_left_19in.stl    249.3 x 205.0 x 88.1 mm  left half, open tray + 5 male dovetails
2. V5_chassis_right_19in.stl   241.3 x 205.0 x 88.1 mm  right half, open tray + 5 female grooves
3. V5_lid_left_sealed.stl      222.1 x 198.3 x 19.57 mm left shallow screw-on cover
4. V5_lid_right_sealed.stl     222.1 x 198.3 x 19.53 mm right shallow screw-on cover + fan ribs
5. V5_rear_cable_comb.stl       26.4 x   4.0 x 69.4 mm  snap-in rear-left cable comb (unchanged)
6. V5_splice_plate_front.stl    32.0 x  12.0 x  4.0 mm  front top splice plate, 4x M3
7. V5_splice_plate_rear.stl     23.0 x  11.4 x  4.0 mm  rear top splice plate, 4x M3

WHAT CHANGED FROM V5 assembly_supports_v2
1. SEAM JOINT (X = 241.3): VERTICAL SLIDING DOVETAILS ("FEATHER & WEDGE") + TOP SPLICE PLATES
   - Added 5 tapered vertical dovetails along the X = 241.3 seam (male tongues on LEFT chassis,
     female grooves on RIGHT chassis), open at top and bottom (zero added overhang):
     * Front wall:  Y = 11.0,  Z = 0.0..84.1 mm, 7.5 mm deep, 6.0 mm neck / 10.0 mm head, 0.31 deg taper
     * Floor 1:     Y = 58.0,  Z = 0.0..17.7 mm, 8.0 mm deep, 16.0 mm neck / 24.0 mm head, 1.13 deg taper
     * Floor 2:     Y = 107.5, Z = 0.0..17.7 mm, 8.0 mm deep, 16.0 mm neck / 24.0 mm head, 1.13 deg taper
     * Floor 3:     Y = 157.0, Z = 0.0..17.7 mm, 8.0 mm deep, 16.0 mm neck / 24.0 mm head, 1.13 deg taper
     * Rear wall:   Y = 196.5, Z = 0.0..79.8 mm, 4.2 mm deep, 6.0 mm neck / 9.6 mm head, 0.29 deg taper
   - Sliding clearance (v4): 0.32 mm per Y side from seam to tip, 0.25 mm at the X tip. Verified 0.000 mm3 overlap
     across full vertical slide (dz = 0..85 mm); resists X pull-apart through the full 17.7 mm
     bottom floor as well as front and rear walls.
   - Kept both top splice plates and all 8 straight-down M3 screws (covers off). The rear splice
     plate is shifted slightly rearward to Y = 190.8..202.2 (screws at Y = 193.6 / 199.4) to give
     the continuous rear wire trough clean passage in front of it.

2. FAN BAY: CORNER LIPS + MATCHING LID LOCATING RIBS (FRAGILE 0.4 mm SEPTUM REMOVED)
   - Removed the 0.4 mm thick x 80.75 mm tall septum (Y = 106.8..107.2, Z = 3.7..84.45).
   - Shifted the front fan wall 1.6 mm forward (Y = 25.8 -> 24.2) so both fan pockets keep their
     full 81.0 x 26.0 x 80.75 mm clearance (Fan 1: Y 24.2..105.2; Fan 2: Y 107.2..188.2;
     X 329.5..355.5; floor Z 3.7; lid underside Z 84.45) while adding a stout 2.0 mm thick
     center locator rib (Y = 105.2..107.2).
   - Bottom corner lips on the right chassis floor: 8.0 mm tall (Z = 3.7..11.7), 3.0 mm thick
     in X, 12.0 mm long along each corner on both -X and +X sides, tied across the 2.0 mm
     center bottom rib. All lips sit outside the circular 80 mm fan rotor opening.
   - Matching locating edges/ribs on the right lid underside: 5.0 mm tall (Z = 79.45..84.45)
     at the fan corners and center divider. Right lid stays shallow (19.53 mm) and prints top-
     face down with near-zero overhang (0.1 mm2).

3. CONTINUOUS FAN WIRE GUIDE TO REAR EXIT & SPARK REAR I/O / CABLE COMB
   - Assumption: the exact USB fan adapter location was not specified, so the wire guide routes
     both fan leads to TWO exits: (A) a direct rear exit notch for an external rack USB power
     adapter, and (B) across the seam to the Spark rear I/O / rear-left cable comb bay.
   - Floor wire guide rail along the +X intake side of both fans (X = 358.5..365.5 interior,
     7.0 mm wide x 7.7 mm deep, Z = 4.0..11.7, outer retaining wall X = 365.5..368.0) from
     Y = 24.2 to Y = 192.0. Both Fan 1 and Fan 2 leads tuck behind the bottom corner lips out
     of the airflow and rise into the rear top trough.
   - Open-top rear wire trough (Z = 76.1..84.1, 8.0 mm deep, zero overhang, zero lid pinch):
     * Enlarged top fan wire notches (7.0 x 8.0 mm) at Y = 24.2 and Y = 188.2 (X = 338.5..345.5).
     * Passes around front of the (350, 196) lid screw (Y = 187.5..192.5, 5.0 x 8.0 mm) ->
       rear right trough (Y = 189.0..195.0, 6.0 x 8.0 mm) -> open right rear relief bay
       (X = 262..286).
     * Exit A (direct rear): open-top 10.0 x 8.0 mm rear exit notch at X = 268.0..278.0,
       Y = 200.5..205.0 (Z = 76.1..88.1).
     * Exit B (to Spark rear I/O / rear-left cable comb): continues across the seam at
       Y = 184.5..190.3 (5.8 x 8.0 mm, in front of the rear splice plate and lid screw posts) ->
       open left rear relief bay (X = 148..220) -> 7.0 x 8.0 mm pass-through at X = 138..148 ->
       Spark rear I/O and far-left cable bay (CABLE_PASS & V5_rear_cable_comb.stl).
   - Verified 0.000 mm3 obstruction across all 8 segments (fits two 80 mm fan leads + 4-pin PWM
     connector turned on edge).

HARDWARE
- 8x M3 x 12 mm socket-head screws for the two top splice plates (4 per plate; thread-forming
  into 2.6 mm printed pilots; do not overtighten).
- 12x M3 x 12-16 mm screws for the two covers.
- 2x 80 x 80 x 25 mm fans (e.g. Noctua NF-A8 5V PWM), BARE (remove rubber anti-vibration pads).
- No M4 seam bolts.

ASSEMBLY ORDER
1. Place the LEFT chassis half flat on a bench (Z = 0 down).
2. Hold the RIGHT chassis half directly above the seam (X = 241.3), align its 5 female grooves
   over the 5 tapered male dovetails on the left half, and slide the right half straight DOWN
   until both bottom faces sit flush on the bench (Z = 0).
3. With both covers off, drop the front and rear splice plates into their top pockets and drive
   the 8 M3 splice screws straight down to lock the halves vertically and at the top.
4. Lower the DGX Spark into the center bay (front grille facing +X toward the fans).
5. Drop both bare 80 x 80 x 25 mm fans straight down into the bottom corner cradles. Tuck Fan 1
   and Fan 2 leads into the +X floor wire guide rail (or Fan 2's top notch), run them into the
   rear open-top trough, and route either out the direct rear exit (X = 268..278) or across the
   seam to the Spark rear USB / left cable comb.
6. Set the left and right covers on (the right cover's underside ribs index the top of the fan
   frames) and fasten the 12 cover screws. Snap in V5_rear_cable_comb.stl at the rear-left.

PRINT ORIENTATION & SUPPORTS
- Chassis halves: floor down (Z = 0 on the bed).
  * Measured overhangs (>45 deg from vertical, above bed):
    - Left chassis:  400.3 mm2 (rack-ear slots + left cable-pass lintel; 0 mm2 added by dovetails)
    - Right chassis: 709.5 mm2 (rack-ear slots + front intake lintel; 0 mm2 added by lips/wire guide)
  * Use tree/normal supports ONLY for rack-ear slots, left cable-pass lintel, and right front intake
    lintel. Dovetails, corner lips, and wire troughs need NO supports.
- Covers: flat outer top face DOWN on the bed.
  * Measured overhangs: Left 0.0 mm2, Right 0.1 mm2 (no supports needed).
- Splice plates: flat on the bed, counterbores facing up (0.0 mm2 overhang).
- Cable comb: lay on its large flat face.
- Recommended material: PETG or ASA/ABS, 3-4 walls, 20-25% gyroid infill.

PRINT CAUTIONS
- Print the chassis halves floor down (Z = 0 on the bed).
- Print the covers with the flat outer top face DOWN. Left as stored, the covers have a large
  underside overhang.
- Supports: rack-ear slots, left cable-pass lintel, and right front intake lintel.
- A cover does not fit on the same plate as a chassis half. The splice plates and cable comb
  can go in the leftover strip.
- Splice plates have only 0.8 mm of plastic under the counterbores: do not overtighten the M3
  screws.
- Lid screw posts stand 0.1 mm proud. Minor.
- Use bare 80 x 80 x 25 mm fans only, without the anti-vibration pads.
- The dovetail side gap is now 0.32 mm per side, but check the fit by hand before forcing it.
  If a groove still drags, look for elephant foot on the first layer or stray wisps in the
  grooves rather than forcing the halves together.
- This is a test-print design, not a certified engineering package.
