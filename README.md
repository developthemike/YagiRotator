# Azimuth/elevation rotator for the ARRL 2 m / 70 cm yagi

![The rotator with its printed parts labelled](images/rotator.png)

Two identical worm-gear drives, each turned by a NEMA 17 stepper motor. The lower drive turns the antenna in azimuth, the upper one in elevation.

| | |
|---|---|
| Azimuth travel | Full circle. Stay within 180° of home either way so the cables don't wind up |
| Elevation travel | 0° to 180°, so it can go over the top |
| Gear ratio | 40:1, holds position with the motors off (by calculation) |
| Resolution | 0.045° per full motor step |
| Gear play | about 0.6° |
| Output torque | 2.4 to 4.7 N·m calculated, against an estimated need of 1.5 N·m |
| Filament | about 0.85 kg |
| Printer size needed | 120 × 100 mm bed, 91 mm tall |

**Files:** [Assembly_Guide.pdf](Assembly_Guide.pdf) shows how to build it, one step per page with exploded and close-up views. `STL/` has the printed parts (the ending `_x2` means print two), `Yagi_Rotator.f3d` is the full Fusion design with moving joints, and `Yagi_Rotator.step` is for other CAD programs.

## Check these before you print

1. **Boom diameter.** The antenna's instruction sheet gives no dimensions, so the boom was scaled from its drawings: about 17.5 mm. The clamp takes 15 to 26 mm with the same bolts. Measure yours.
2. **Mast diameter.** The socket fits a 33.4 mm mast (1 in. Schedule 40 PVC). For a different one, open the design in Fusion, go to Modify > Change Parameters, change `mast_od`, and export part 07 again. Sizes 25.4 mm and 42.2 mm were tested in the model.
3. **Bearing fit.** Print one part 06 first; it takes only 4 g. A 608 bearing should push in by hand. If it doesn't, change `brg_fit` (0.15 mm now) and export parts 01 and 06 again.

## Print these

Every file is already in its printing position. Use PETG or ASA. PLA can soften next to a warm motor or in the sun.

General settings: 0.2 mm layers, 4 walls, 40% infill, no supports.

| File | Qty | Weight each | Different settings |
|---|---|---|---|
| 01 Drive Housing | 2 | 119 g | |
| 02 Worm | 2 | 19 g | 0.12 mm layers, 100% infill, 8 mm brim, supports from the bed only |
| 03 Worm Wheel | 2 | 68 g | 100% infill |
| 04 Output Flange | 2 | 73 g | 100% infill, because it carries the highest stress |
| 05 Shaft Cap | 2 | 4 g | |
| 06 Worm Bearing Carrier | 2 | 4 g | |
| 07 Mast Socket | 1 | 121 g | |
| 08 Elbow Bracket | 1 | 88 g | |
| 09 Boom Saddle | 1 | 46 g | |
| 10 Boom Clamp Cap | 2 | 8 g | |

## Buy these

| Qty | Part | Where it goes |
|---|---|---|
| 2 | NEMA 17 stepper motor, 42 × 42 × 40 mm, 0.4 N·m or more, 5 mm **D-shaft** 22 to 24 mm long | One per drive. A round shaft won't fit |
| 4 | 6806-2RS bearing (30 × 42 × 7 mm) | Output shafts |
| 4 | 608-2RS bearing (8 × 22 × 7 mm) | Worms |
| 16 | M4 × 20 socket head screw | Joins the main parts. **Longer ones hit the gears** |
| 2 | M4 × 30 socket head screw | Mast clamp |
| 4 | M4 × 40 socket head screw | Boom clamp |
| 22 | M4 nut | |
| 8 | M3 × 8 socket head screw | Motors |
| 8 | M3 × 25 socket head screw | Worm wheels |
| 8 | M3 × 16 countersunk screw | Shaft caps. They cut their own thread |
| 2 | M3 × 6 set screw | Worm to motor shaft |
| 10 | M3 nut | |
| 2 | 5 × 3 mm disc magnet | Home position |
| 2 | A3144 hall sensor | Home position |

You also need super glue, silicone or PTFE grease, cable ties, hex keys (1.5, 2, 2.5 and 3 mm), and a 2.5 mm hex driver with a shaft at least 80 mm long and no thicker than 4 mm. For the two sensors you need a soldering iron, heat-shrink, thin wire, a multimeter, a 5 V supply and a 10 kΩ resistor.

## Assembly in short

The full instructions are in [Assembly_Guide.pdf](Assembly_Guide.pdf). This list uses the same step numbers.

### Part A: the drive (build two)

![Exploded view of one drive](images/exploded.png)

- **A1 Nuts in the housing floor.** Glue four M4 nuts into the hex pockets. The lower drive hangs upside down, so loose nuts would fall out.
- **A2 Home sensor in the outside rib.** Solder wires to the hall sensor and glue it into the groove, printed side facing the centre.
- **A3 Set screw in the worm.** Slide an M3 nut into the slot at the motor end, then start the set screw into it from the side.
- **A4 Worm, bearings and carrier.** Push a 608 bearing onto each end of the worm. Slip the carrier over the one at the motor end, with its deep pocket facing the worm, and slide the stack into the tunnel.
- **A5 Motor.** Fit it with four M3 × 8 screws from the housing side. The fourth one can't go in through the long hole from outside. Lay it in the groove between two floor ribs, then push it along with the driver through the long hole.
- **A6 Lock the worm to the motor shaft.** Turn the worm until the set screw shows in the side hole, and tighten it onto the flat of the shaft.
- **A7 Main bearings.** Press a 6806 bearing into each side of the centre tube.
- **A8 Nuts and magnet in the flange.** Glue in four M4 nuts. Find the magnet face that switches the sensor, then glue the magnet into the rim with that face outward.
- **A9 Worm wheel on the flange.** Use four M3 × 25 screws and M3 nuts. The raised ring of the wheel goes against the flange.
- **A10 Flange into the housing.** Grease the worm. Lower the shaft through both bearings and let the flange turn a little as the teeth engage.
- **A11 Shaft cap.** Turn the drive over and fit the cap with four M3 × 16 screws. Tighten them evenly, just until the flange no longer rocks.

### Part B: the rotator

![Cut-away through both drives](images/cutaway.png)

- **B1 Elbow bracket on the lower drive.** Four M4 × 20 screws go into its closed back. Do this first, because the upper drive covers two of them.
- **B2 Upper drive on the bracket.** Fit it with four M4 × 20 screws, motor at the top. The upper motor points to the front of the antenna and the lower motor to the rear.
- **B3 Mast socket on the lower flange.** Fit it with four M4 × 20 screws. Mark the magnet's side on the socket.
- **B4 Boom saddle on the upper flange.** Fit it with four M4 × 20 screws, the V-groove in line with the magnet. The boom is then level at home.
- **B5 Cables.** Feed them through the opening in the bracket, down the hollow shaft, and out of the slot in the mast socket.
- **B6 Onto the mast.** Slide the socket on, turn the marked side north, and tighten the two M4 × 30 screws. An optional M5 bolt through the cross hole stops it twisting in wind.

## Mount the antenna (steps C1 and C2)

![The rotator holding the antenna at 40° elevation](images/with_antenna.png)

- **Clamp it at the balance point,** in the bare stretch of boom between the 2 m and 70 cm reflectors. The estimate is 184 mm ahead of the 2 m reflector. Check by balancing the boom on a finger.
- **Keep the elements vertical and on the outer side.** Turned sideways, the 2 m elements would hit the mast.
- **Leave room to swing.** The antenna sweeps a 550 mm radius. Keep 0.6 m of mast below the rotator clear of anything sticking out more than 55 mm from the mast's centre.
- **Use a PVC or fiberglass top section if you can.** A metal mast this close to the elements can detune the antenna.
- **Leave a loop of slack coax** at the boom.

## Run the motors (step C3)

The electronics are not part of this design. You need two stepper drivers and a controller.

- **Steps per degree:** 22.22 full steps, 177.8 at 1/8 microstepping, or 355.6 at 1/16.
- **Home position:** each sensor switches to low when its magnet lines up. Add a 10 kΩ pull-up resistor if your controller has none. Elevation home is horizontal. Azimuth home is the direction the magnet in the lower flange faces, so for home at north, turn the mast socket until that magnet faces north before you tighten it.
- **Controller:** a close match is the [SatNOGS Arduino Uno and CNC shield controller](https://wiki.satnogs.org/SatNOGS_Arduino_Uno/CNC_Shield_Based_Rotator_Controller). It drives NEMA 17 motors with A4988 drivers and works with Hamlib and Gpredict. Its [firmware](https://satnogs-rotator-firmware-knegge-aa961ddb684214370854d6e653cfe93.gitlab.io/stepper__motor__controller_8ino_source.html) expects a 54:1 gearbox, so change `RATIO` to 40 and `DEFAULT_HOME_STATE` to `LOW`. This pairing has not been tested.

## Strength check

![Loads, stress, strain and movement in the worst case](images/simulation.png)

This is a calculated worst case: the antenna tip is snagged while both motors push at full torque, in a 45 mph (20 m/s) wind. It was solved with Claude's own finite-element solver, not Autodesk's, for PETG printed with 4 walls and 40% infill.

| | At rest, no wind | Worst case | PETG limit |
|---|---|---|---|
| Highest stress (von Mises) | 0.8 MPa | 10.5 MPa | about 39 MPa |
| Pull between layers at the weakest spot | 0.7 MPa | 7 to 8 MPa through the wall, 14 MPa at the sharp corner | about 16 MPa |
| Largest stretch | 0.05% | 0.76% | more than 2.6% |
| Antenna tip moves | 0.3 mm | 21 mm | |
| Aim shifts | 0.004° | 3° | |

The limits come from one brand's [PETG data sheet](https://cdn.shopify.com/s/files/1/1745/6181/files/prusament-petg-v0-technical-data-sheet.pdf). Yours may differ.

![Close-up of the weakest spot, where the shaft meets the disc](images/weak_spot.png)

- **The weakest spot is where the shaft meets the disc on part 04.** Averaged through the wall, it has about twice the strength it needs.
- **The peak at the sharp corner is the least certain number.** It kept rising as the calculation got finer.
- **Printing part 04 at 100% infill helps.** It cuts that peak from about 14 to 9 MPa.

## What has been checked, and what hasn't

Checked in the model:

- No parts collide in 30 positions covering 0° to 180° elevation and the full azimuth circle. The antenna stays at least 10 mm clear of the rotator.
- The worm and wheel keep a 0.17 mm gap through a full tooth.
- The assembly steps work in the order given: every part goes in without hitting another, and a tool reaches every screw.
- Every STL is watertight, matches the Fusion model, and has no layer that starts in mid-air.
- In the worst case above, the worm and wheel spread apart by about 0.1 mm. Their teeth overlap by 3.2 mm, so they stay engaged.

Not checked:

- **Nothing has been printed yet.** Expect to adjust fits for your printer.
- The antenna's size and weight (about 0.5 kg) are estimates from the drawings.
- The torque figures are calculated. Real friction depends on the print and the grease.
- The strength check covers a steady 45 mph wind. Gusts, shaking, repeated loads, heat and ageing were left out.
- The rotator is not weatherproof. Take it down or cover it in bad weather.
