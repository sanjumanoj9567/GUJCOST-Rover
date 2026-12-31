# GUJCOST-Rover

Proposed for the **Senior Autonomous Ground Vehicle** category at **Robofest Gujarat 6.0**.

A six-wheel rover designed in Autodesk Fusion. A rocker-bogie suspension and mechanical bar differential link the two sides of the chassis. Four corner wheels steer, and a servo-driven arm carries a two-finger gripper.

![Studio view of the rover with the arm extended](Images/Rover-Studio.png)

[Complete Fusion assembly](CAD/Complete%20Assembly/GUJCOST%20Rover%20Design%20Proposal.f3z) · [STEP assembly](CAD/Complete%20Assembly/GUJCOST%20Rover%20Design%20Proposal.step) · [Hardware list](Bill%20of%20Materials/Mechanical_Hardware_Requirements.xlsx)

[3D printing and quantities](#3d-printing)

## Dimensions

| Measurement | Dimension | Drawing |
| --- | ---: | --- |
| Length across the outer edges of the tyres | 737.74 mm | Side view |
| Width across the outer edges of the tyres | 768.09 mm | Front view |
| Height in the illustrated arm position | 405.31 mm | Front view |

All dimensions are in millimetres. The table uses the larger reading where views differ. Length and width cover the tyres. The gripper can extend beyond this footprint.

### Dimensioned views

![Side view with tyre spacing and overall length](Images/Drawings/Side.png)

![Front view with overall width and height](Images/Drawings/Front.png)

![Top view with chassis dimensions and wheel layout](Images/Drawings/Top.png)

## Mechanical design

| System | Proposed specification |
| --- | --- |
| Chassis | Aluminium extrusion frame with a perforated equipment panel and corner brackets |
| Drive | Six independent Rhino 12 V geared motors with quadrature encoders, 300 rpm base speed, one driver per wheel |
| Wheels | 135 mm nominal outside diameter, 30 mm hub bore |
| Steering | Four-wheel Ackermann steering with four TowerPro MG995 servos. The middle wheels remain aligned with the chassis. |
| Suspension | Two rocker-bogie assemblies coupled by a centre-pivoted differential beam |
| Manipulator | Six-axis arm with a sheet-metal frame, six MG996R servos and a two-finger gripper |
| Arm geometry | 125 mm shoulder height above the arm base, two 135 mm links and 80 mm from wrist to gripper tip |

The arm has a theoretical **350 mm planar reach** from the shoulder when fully extended (135 + 135 + 80 mm). Joint limits and interference can reduce the usable reach.

### Arm and gripper

![Arm servos, sheet-metal frame and gripper](Images/Drawings/Arm.png)

![Arm reach and mounting plate dimensions](Images/Drawings/Reach.png)

## Proposed electronics and power

The Raspberry Pi processes depth images and LiDAR scans for mapping and obstacle detection. Three ESP32-S3 controllers share data over CAN and handle wheel motion, auxiliary controls and sensor readings.

| Subsystem | Proposed hardware |
| --- | --- |
| Computing | Raspberry Pi 5 with 8 GB RAM and three ESP32-S3 DevKitC-1 boards |
| Vision and ranging | OAK-D Lite depth camera, SLAMTEC RPLiDAR A2M12 and four Benewake TF-Luna rangefinders |
| Orientation and tracking | BNO085 9-axis IMU and TCRT5000L five-channel infrared array |
| Servo control | Two PCA9685 16-channel PWM boards |
| Battery | 12.8 V, 15 Ah LiFePO₄ pack |
| Power distribution | Fused battery supply, emergency stop, XL4015 step-down module and 300 W adjustable DC–DC converter |
| Cooling | Closed water loop with a water block, pump, 120 mm radiator and two 120 mm fans |

Payload, travel speed and obstacle clearance still require physical testing.

### Electrical architecture

The diagram shows the proposed power rails, CAN network and sensor interfaces. Its lower servo label assigns six MG996R units to the suspension. The mechanical design uses those six servos for the arm. Confirm the channel assignments before wiring.

![Power distribution, CAN network and controller connections](Images/Drawings/Wiring.png)

### Power module and mounting panel

![Power module assembly sequence](Images/Drawings/Power.png)

![Equipment panel hole pattern and mounting rails](Images/Drawings/Panel.png)

## Exploded assembly

![Labelled rover assembly](Images/Drawings/Assembly.png)

![Exploded assembly sequence with close-ups of the suspension and wheel mounts](Animations/Rover-Assembly.gif)

[Full exploded view](Images/Rover-Exploded.png) · [Original 1080p animation (AVI)](Animations/Rover-Exploded-Assembly.avi)

## How the suspension works

The bogie pivots between two wheels, allowing one to rise as the other drops relative to the pivot. The rocker connects the bogie to the third wheel and pivots at the chassis.

| Rocker-bogie side view | Bar differential |
| --- | --- |
| ![Side profile showing both suspension pivots](Images/Rocker-Bogie-Side.png) | ![Beam, centre pivot and connecting rods](Images/Differential-Isometric.png) |

When one rocker turns relative to the chassis, its link rotates the differential beam about the central pivot. The opposite end moves in the other direction, coupling the two rockers and helping the chassis follow their average pitch.

[Isometric suspension](Images/Rocker-Bogie-Isometric.png) · [Differential from above](Images/Differential-Top.png) · [Front view](Images/Differential-Front.png) · [Rod-end detail](Images/Differential-Rod-End.png)

![Rocker and bogie joint angles](Images/Drawings/Suspension.png)

## Wheel profile and steering

![Wheel diameter and hub bore](Images/Drawings/Wheel.png)

During a turn, the front and rear wheels steer in opposite directions. The inside wheels follow a tighter radius than the outside wheels, so they steer through larger angles. The middle wheels stay aligned with the chassis.

![Wheel alignment around the common turning centre](Images/Drawings/Steering.png)

![Steering geometry and angle definitions](Images/Drawings/Geometry.png)

## Subassemblies

| Chassis | Steering and drive | Manipulator |
| --- | --- | --- |
| ![Chassis and mounting plates](Images/Chassis-Isometric.png) | ![Steerable wheel module](Images/Wheel-Isometric.png) | ![Arm and gripper](Images/Arm-Isometric.png) |
| [Top](Images/Chassis-Top.png) · [Side](Images/Chassis-Side.png) · [Corner bracket](Images/Chassis-Corner-Bracket.png) | [Motor](Images/Wheel-Drive-Motor.png) · [Steering](Images/Wheel-Steering.png) · [Side](Images/Wheel-Side.png) · [Middle wheel](Images/Middle-Wheel-Isometric.png) | [Side](Images/Arm-Side.png) · [Gripper](Images/Gripper-Isometric.png) · [Gear linkage](Images/Gripper-Mechanism.png) |

## Orthographic views

| Front | Rear |
| --- | --- |
| ![Front](Images/Rover-Front.png) | ![Rear](Images/Rover-Rear.png) |
| **Side** | **Top** |
| ![Side](Images/Rover-Side.png) | ![Top](Images/Rover-Top.png) |

## Working with the CAD files

1. Install Git LFS before cloning. For an existing clone, run `git lfs install` and then `git lfs pull` from the repository root.
2. Upload the F3Z archive to a Fusion project to inspect the native assembly. Use the STEP assembly to view the geometry in another CAD system.
3. Browse [CAD/Components](CAD/Components) for 228 individual STEP exports arranged by Fusion assembly. Files ending in `- body.step` contain the parent component’s own geometry without its children.

The export count includes assemblies and individual parts. Use the [mechanical hardware workbook](Bill%20of%20Materials/Mechanical_Hardware_Requirements.xlsx) for fastener quantities and locations.

## 3D printing

For one rover, print **30 pieces from [29 STL files](3D%20Printing%20Files)**. Print two copies of the **Coupler to Differential Connector** and one copy of every other file. The links below open each STL on GitHub.

| Part | STL files by position | Pieces per rover |
| --- | --- | ---: |
| Bogie Joint | [Left](3D%20Printing%20Files/Bogie%20Joint%20%28Left%29.stl) · [Right](3D%20Printing%20Files/Bogie%20Joint%20%28Right%29%20.stl) | 2 |
| Coupler to Bogie Connector | [Left](3D%20Printing%20Files/Coupler%20to%20Bogie%20Connector%20%28Left%29.stl) · [Right](3D%20Printing%20Files/Coupler%20to%20Bogie%20Connector%20%28Right%29.stl) | 2 |
| Coupler to Chassis Joint | [Left](3D%20Printing%20Files/Coupler%20to%20Chassis%20Joint%20%28Left%29.stl) · [Right](3D%20Printing%20Files/Coupler%20to%20Chassis%20Joint%20%28Right%29.stl) | 2 |
| Rocker Bogie to Chassis Connector | [Left](3D%20Printing%20Files/Rocker%20Bogie%20to%20Chassis%20Connector%20%28Left%29%20.stl) · [Right](3D%20Printing%20Files/Rocker%20Bogie%20to%20Chassis%20Connector%20%28Right%29.stl) | 2 |
| Rocker Coupler | [Left](3D%20Printing%20Files/Rocker%20Coupler%20%28Left%29.stl) · [Right](3D%20Printing%20Files/Rocker%20Coupler%20%28Right%29.stl) | 2 |
| Rocker Servo Mount | [Front Left](3D%20Printing%20Files/Rocker%20Servo%20Mount%20%28Front%20Left%29.stl) · [Front Right](3D%20Printing%20Files/Rocker%20Servo%20Mount%20%28Front%20Right%29.stl) · [Back Left](3D%20Printing%20Files/Rocker%20Servo%20Mount%20%28Back%20Left%29%20.stl) · [Back Right](3D%20Printing%20Files/Rocker%20Servo%20Mount%20%28Back%20Right%29%20.stl) | 4 |
| Servo Mount to Motor Mount | [Front Left](3D%20Printing%20Files/Servo%20Mount%20to%20Motor%20Mount%20%28Front%20Left%29.stl) · [Front Right](3D%20Printing%20Files/Servo%20Mount%20to%20Motor%20Mount%20%28Front%20Right%29.stl) · [Back Left](3D%20Printing%20Files/Servo%20Mount%20to%20Motor%20Mount%20%28Back%20Left%29.stl) · [Back Right](3D%20Printing%20Files/Servo%20Mount%20to%20Motor%20Mount%20%28Back%20Right%29.stl) | 4 |
| Motor Mount | [Front Left](3D%20Printing%20Files/Motor%20Mount%20%28Front%20Left%29.stl) · [Front Right](3D%20Printing%20Files/Motor%20Mount%20%28Front%20Right%29.stl) · [Back Left](3D%20Printing%20Files/Motor%20Mount%20%28Back%20Left%29.stl) · [Back Right](3D%20Printing%20Files/Motor%20Mount%20%28Back%20Right%29.stl) | 4 |
| Middle Motor Mount | [Left](3D%20Printing%20Files/Middle%20Motor%20Mount%20%28Left%29.stl) · [Right](3D%20Printing%20Files/Middle%20Motor%20Mount%20%28Right%29.stl) | 2 |
| Coupler to Differential Connector | [STL](3D%20Printing%20Files/Coupler%20to%20Differential%20Connector.stl) | 2 |
| Differential Beam Center Block | [STL](3D%20Printing%20Files/Differential%20Beam%20Center%20Block.stl) | 1 |
| Differential Beam Side Block | [Left](3D%20Printing%20Files/Differential%20Beam%20Side%20Block%20%28Left%29.stl) · [Right](3D%20Printing%20Files/Differential%20Beam%20Side%20Block%20%28Right%29.stl) | 2 |
| Differential Joint | [STL](3D%20Printing%20Files/Differential%20Joint.stl) | 1 |

### Before slicing

- Import at 100% scale in millimetres. The Coupler to Differential Connector should measure **29 × 50 × 25 mm** in its exported orientation.
- Keep the position labels during assembly. The front and back servo-to-motor connectors share a mesh on each side. Use two left and two right in total.
- Check bearing seats and fastener holes on a test print before producing the full set. The mesh checks do not establish fit or load capacity.

## Terrain render

![CAD rendering of the rover on dry, cracked terrain](Images/Rover-Terrain.png)
