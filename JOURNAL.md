# PROJECT VALIANT – Main Desk CAD Design

**Date:** December 25, 2026  
**Time Spent:** 4 hours 24 minutes  
**Subsystem:** Main Desk  
**Status:** Complete

## Work Completed

Designed and completed the CAD model and assembly of the main operator desk for PROJECT VALIANT using Onshape.

The desk was designed to accommodate all four crew positions: Driver, Loader, Gunner, and Commander. The overall desktop dimensions were established at 94.5 × 39.375 inches, with a ¾-inch-thick desktop.

Created the desktop and perimeter frame using standard lumber dimensions. Designed custom 3D-printed corner connectors with hollow interiors and mounting holes to help align and secure the frame. Added screws and assembled all four corner connections.

Designed and positioned three evenly spaced middle crossmembers to provide additional support beneath the desktop. Calculated equal spacing of 21.75 inches between the perimeter end rails and crossmembers. Created custom T-brackets to connect the crossmembers to the main frame and incorporated them into the assembly.

Developed the support structure using 4×4 lumber with actual dimensions of 3.5 × 3.5 inches. Established the leg length at 25.75 inches to achieve a finished desk height of approximately 30 inches, including the desktop and supporting frame.

Completed the main desk assembly in Onshape, bringing together the desktop, perimeter frame, corner connectors, fasteners, crossmembers, T-brackets, and support components.

## Outcome

The main desk CAD design is complete. The assembly provides the structural foundation for the four operator stations and will serve as the base for the remaining PROJECT VALIANT subsystems.

## Next Steps

- Begin designing the ammunition rack.

# PROJECT VALIANT – Main Desk Structural Revision

**Date:** December 26, 2026  
**Time Spent:** 1 hour 18 minutes  
**Subsystem:** Main Desk  
**Status:** Complete

## Work Completed

Revisited the completed main desk design and updated its structural components to improve strength and long-term durability.

Redesigned all four corner connectors and six T-brackets to use ⅛-inch steel instead of 3D-printed PETG.

Updated the fastener specifications to use screws ⅜ inch shorter than the original hardware, accounting for the revised bracket thickness while maintaining the existing screw diameter and head style.

Rebuilt the main desk assembly in Onshape, incorporating the revised steel bracket designs and updated fasteners.

Ran updated simulations to evaluate the revised design and review its structural configuration.

Finalized the steel bracket fabrication drawings, verified fastener engagement and connection dimensions, and prepared the updated steel and hardware bill of materials.

## Simulation Results

The updated simulations produced the following estimated load comparisons:

| Load Case | Before | Revised Design |
|---|---:|---:|
| Spread evenly | ~10,000 kg | ~4,000 kg |
| One spot mid-panel | ~900 kg | ~900 kg |
| Sideways push | ~150–300 kg | ~50–100 kg |

The revised design showed lower estimated load capacity under evenly distributed loading and sideways pushing, while the estimated mid-panel point-load capacity remained unchanged.

These figures represent simulation estimates and should not be treated as verified safe working loads. Physical testing and appropriate structural validation are required before relying on the desk under these loads.

## Outcome

The Main Desk subsystem is fully complete. Its CAD assembly, steel bracket designs, fabrication drawings, fastener specifications, simulations, and bill of materials have been finalized.

## Next Steps

- Begin designing the PROJECT VALIANT ammunition rack.

# PROJECT VALIANT – Ammunition Rack Design

**Date:** December 27, 2026  
**Time Spent:** 3 hours 18 minutes  
**Subsystem:** Ammunition Rack  
**Status:** Design Complete

## Work Completed

Designed and finalized the ammunition storage system for PROJECT VALIANT, exploring different construction methods before settling on the final design.

Initially explored a box-based storage concept using ½-inch plywood. This involved considering four removable modules, each holding six horizontally positioned 2 L bottles, with slot-together panels to simplify assembly and reduce hardware requirements.

Established preliminary bottle dimensions, including an approximate 4.5-inch maximum diameter, 13-inch length, and 4.75-inch slot width. Considered material requirements and estimated the plywood needed for the box-based approach.

After evaluating the practicality of the box concept, decided to return to the original dowel-based support design. This approach offered a simpler and more accessible way to store and retrieve bottles without requiring individual enclosed compartments.

Finalized the ammunition rack around the dowel-based support arrangement, with parallel supports beneath horizontally stored bottles.

## Final Design Specifications

- Total capacity: 24 bottles.
- Arrangement: 4 rows of 6 bottles.
- Bottle type: 2 L soda bottles.
- Bottle orientation: Horizontal, with caps facing the gunner.
- Support system: Parallel dowel-based supports.
- Preliminary bottle diameter: 4.5 inches.
- Bottle slot spacing reference: 4.75 inches.
- Construction: Modular rack design.
- Finish: Matte black.

## Outcome

Completed the ammunition rack design after evaluating and comparing multiple construction approaches. The final dowel-based concept was selected and finalized, completing the CAD design phase of the ammunition rack subsystem.

The ammunition rack is now design-complete and ready for the fabrication phase.

# PROJECT VALIANT – Control Keybind Documentation

**Date:** December 30, 2026  
**Time Spent:** 12 minutes  
**Subsystem:** Driver Station / Central Control System  
**Status:** Keybind Recording

## Work Completed

Began documenting the keyboard bindings required for PROJECT VALIANT's custom multi-crew control system.

Established the process for mapping physical controls across the Driver, Loader, Gunner, and Commander stations to keyboard inputs in War Thunder.

The recorded bindings will be used to determine the required inputs, controller logic, and simultaneous keypress handling for the central RP2040 microcontroller.

## Outcome

Established the initial keybind documentation workflow in preparation for designing and programming the centralized control system.

## Next Steps

- Complete recording the keybinds for all four stations.
- Organize bindings by crew position.
- Develop the central controller input architecture.

# PROJECT VALIANT – Steering PCB Design

**Date:** December 30, 2026  
**Time Spent:** 43 minutes  
**Subsystem:** Driver Station – Steering Electronics

### Work Completed
- Completed the steering PCB design in KiCad.
- Designed the circuit around two SPDT microswitches for left and right steering inputs.
- Selected the XKB DM1-16UP-1 vertical hook-lever microswitch.
- Used the existing KiCad footprint `Button_Switch_THT:SW_XKB_DM1-16UP-1`.
- Configured the three-pin JST-XH connector for ground, left signal and right signal.
- Completed component placement and PCB routing.
- Exported Gerber and drill files for PCB fabrication.

### Outcome
The steering PCB design and manufacturing file export are complete. The board is intended to connect both steering pedal switches to the central RP2040 controller, allowing independent left and right steering inputs.

### Next Steps
- Begin mechanical CAD for the steering pedal assembly.
- Design the throttle mechanism and its associated PCB.

# PROJECT VALIANT – Steering Pedal Mechanical CAD

**Date:** December 31, 2026  
**Time Spent:** 1 hour 9 minutes  
**Subsystem:** Driver Station – Steering Controls

### Work Completed
- Completed the mechanical CAD design for the steering pedal assembly.
- Changed the original foot-operated steering concept to a finger-operated pedal design.
- Redesigned the pedal arrangement to accommodate finger presses instead of foot pressure.
- Adjusted the mechanical concept to work with the selected PCB-mounted microswitches.
- Established the revised steering control mechanism for integration with the Driver Station.

### Design Pivot
The original design used two large foot-operated pedals with spring returns. After reconsidering the control layout, I pivoted to smaller finger-operated pedals. This changes the physical interaction while retaining the original steering inputs:
- Left pedal: `A`
- Right pedal: `D`

### Outcome
The steering pedal mechanical CAD is complete, with the revised finger-operated design replacing the original foot-operated concept.

### Next Steps
- Continue with the throttle lever mechanical CAD.
- Design the throttle PCB.
- Integrate the steering and throttle controls with the central RP2040 controller.