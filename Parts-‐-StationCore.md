# Station Core
In active development, nothing has been finalized yet.

## Goal:
Reduction of part count for stations, to enable them to actually be useful as stations rather than slideshows.

Ideally an ISS-type station should be able to be reduced to <30 parts total.  This should leave plenty of room to have a few other reasonable part-count vessels docked at it without resulting in undesirable drops in frame-rate.

### Observations:
A large majority of the part-count used in stations comes not from the 'core' modules of the station, but in all of the adapters, docking ports, solar panels, and structural parts needed to make a nice looking station.

### TODO for prototypes:
* DOS-PWR - Large solar and lab module.
* Add rigid torus model(s)
* Add shipyard model(s)
* Add hatches to all crewed parts (HAB, DOS, COS)
* Add end-caps to cylinder HAB modules geometry
* setup proper end-caps for HAB parts
* Add optional solar panels to HAB modules where applicable.
  * Will include for standard inflatable habs on one end only?
* DOS module engine thrust and heat
* RealPlumes setup for SC-D parts
* Setup categories for all parts
* Fix part search tags for all parts
* Cost balance for all parts

----
## Planned Parts (**bold** denotes prototype available)
* DOS Based Modules - Dockable Orbital Segment
  * **ST-DOS-COM** - Service Module (bottom cylinder)
  * **ST-DOS-HAB** - Habitation Module (full tapered)
  * **ST-DOS-TKS** - TKS Service Module - Lab/Hab Combo (short tapered)
  * **ST-DOS-LAB** - Lab Module (bottom tapered)
  * **ST-DOS-STR** - Storage Module (straight cylinder)
  * **ST-DOS-FEM** - Entertainment Module (dogbone shaped)
  * ST-DOS-PWR - Power and Laboratory, extra large/second set of solar panels.
* USOS Based Modules - Combinable Orbital Segment
  * **ST-COS-HAB-S** - Habitat (short)
  * **ST-COS-HAB-M** - Habitat (medium)
  * **ST-COS-HAB-L** - Habitat (long)
  * **ST-COS-LAB-S** - Lab (short)
  * **ST-COS-LAB-M** - Lab (medium)
  * **ST-COS-LAB-L** - Lab (long)
* Inflatable Habitat/Lab modules
  * **ST-HAB-A** - 2.5m x 5m -> 5m x 5m - Inflatable Hab Module (BA330?)
  * **ST-HAB-B** - 3.75m x 7.5m -> 7.5m x 7.5m - Large Inflatable Hab Module (BA550?)
  * **ST-HAB-C** - 5m x 10m -> 10m x 10m - ExLarge Inflatable Lab/Hab Combo Module (BA2300?)
  * **ST-HAB-D** - 1.25m -> 2.5m dome - BEAM analogue, perhaps an emergency shelter?
  * **ST-HAB-E** - 10m torus, 1.875m core, 2.5m torus diameter
  * **ST-HAB-F** - 20m torus, 2.5m core, 3.125m torus diameter
  * **ST-HAB-G** - 35m torus, 3.75m core, 3.75m torus diameter
  * **ST-HAB-H** - 50m torus, 5m core, 5m torus diameter
* Modular Solar Truss - integrated solar panels and dual-axis sun-tracking (e.g. ISS solar arrays)
  * **ST-MST-ISS** - 2.5m core, ISS sized panels
  * ST-MST-DOS - 1.25m core, no top node, antenna-style multi-axis solar array.
* Multi-Docking Hubs
  * **ST-HUB-DOS** - Multi-Docking Hub - 1.25m DOS variant
  * **ST-HUB-COS** - Multi-Docking Hub - 1.25m COS variant
  * ST-HUB-XXX - Multi-Docking Hub - 2.5m ports
* Solar Panels
  * **ST-GEN-DSP-DOS-S** - Deployable Solar Panel
  * **ST-GEN-DSP-DOS-M** - Deployable Solar Panel
  * **ST-GEN-DSP-DOS-L** - Deployable Solar Panel
  * **ST-GEN-DSP-ISS** - Deployable Solar Panel
* **ST-GEN-WDP** - Welding Docking Port
* ShipCore - Series D
  * **SC-D-CM** - VA Capsule - parachutes, heat-shield, reaction wheel, probe core, batteries, antenna. No rcs or docking port, but has 1.25m top node for user-added port in place of SM/LAS.
  * **SC-D-SM** - VA orbital engines - fuel, engines, batteries
  * **SC-D-LAS** - VA Launch Abort System
* Shipyards / Construction Yards
  * ST-MSY-A - Modular Shipyard - Small
  * ST-MSY-B - Modular Shipyard - Medium
  * ST-MSY-C - Modular Shipyard - Large

----
## Part Stats:
* Part Name
* VOL - Raw geometry volume
* SVOL - Structural Volume
* HVOL - Habitation Volume
* PVOL - Propellant Volume
* LVOL - Life Support/Configurable Volume
* MASS - Total mass of the fully loaded part regardless of if stock or using LS

Part Name    | VOL | SVOL | HVOL | PVOL | LVOL | MASS |
-------------|-----|------|------|------|------|------|
ST-DOS-COM   |     |      |      |      |      |      |
ST-DOS-HAB   |     |      |      |      |      |      |
ST-DOS-LAB   |     |      |      |      |      |      |
ST-DOS-STR   |     |      |      |      |      |      |
ST-DOS-PWR   |     |      |      |      |      |      |
ST-DOS-TKS   |     |      |      |      |      |      |
ST-DOS-FEM   |     |      |      |      |      |      |
ST-COS-HAB-S |     |      |      |      |      |      |
ST-COS-HAB-M |     |      |      |      |      |      |
ST-COS-HAB-L |     |      |      |      |      |      |
ST-COS-LAB-S |     |      |      |      |      |      |
ST-COS-LAB-M |     |      |      |      |      |      |
ST-COS-LAB-L |     |      |      |      |      |      |
ST-HUB-COS   |     |      |      |      |      |      |
ST-HAB-A     |     |      |      |      |      |      |
ST-HAB-B     |     |      |      |      |      |      |
ST-HAB-C     |     |      |      |      |      |      |
ST-HAB-D     |     |      |      |      |      |      |
ST-HAB-E     |     |      |      |      |      |      |
ST-HAB-F     |     |      |      |      |      |      |
ST-HAB-G     |     |      |      |      |      |      |
ST-HAB-H     |     |      |      |      |      |      |

### Module Functions

* Part Name
* Crew - crew capacity as # of seats on the part; may not actually support that many when LS is installed
* SAS - Stock SAS level for part (MJ included on all if installed)
* LAB - Grade of lab; 0 denotes no lab, 1-3 are varying grades (higher/faster return)
* SOL - Integrated solar panel output in EC/S
* LSS - Life-support supplies, in kerbal-days
* LSR - Life-support supported #/% recycled
* LSC - Life-support converter output in kerbal-days/day
* LSH - Life-support habitation value in kerbal-days
* LSM - Life-support multiplier, 0 = none
* WS  - UKS-Workspaces
* PF  - EL-Productivity Factor
  
Part Name    | Crew | SAS | LAB | SOL | LSS | LSR | LSC | LSH | LSM | WS  | LS  | PF  |
-------------|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
ST-DOS-COM   | 3    | 3   | 0   | X   | 60  | 25  | 0   | 60  | 0   | 1   | 1   | 1   |
ST-DOS-HAB   | 3    | 1   | 0   | X   | 120 | 50  | 1   | 120 | 0   | 0.5 | 2   | 1   |
ST-DOS-LAB   | 3    | 1   | 3   | X   | 60  | 65  | 0   | 60  | 0   | 1   | 1   | 1   |
ST-DOS-STR   | 3    | 1   | 0   | X   | 120 | 50  | 1   | 60  | 0   | 2   | 1   | 2   |
ST-DOS-PWR   | 3    | 1   | 2   | X   | 60  | 65  | 0   | 60  | 0   | 0   | 1   | 1   |
ST-DOS-TKS   | 2    | 3   | 1   | X   | 60  | 50  | 0   | 60  | 0   | 1   | 1   | 1   |
ST-DOS-FEM   | 3    | 1   | 2   | X   | 120 | 75  | 2   | 60  | 1.5 | 1   | 1   | 1   |
ST-COS-HAB-S |      |     |     |     |     |     |     |     |     |     |     |     |
ST-COS-HAB-M |      |     |     |     |     |     |     |     |     |     |     |     |
ST-COS-HAB-L |      |     |     |     |     |     |     |     |     |     |     |     |
ST-COS-LAB-S |      |     |     |     |     |     |     |     |     |     |     |     |
ST-COS-LAB-M |      |     |     |     |     |     |     |     |     |     |     |     |
ST-COS-LAB-L |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HUB-COS   |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-A     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-B     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-C     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-D     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-E     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-F     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-G     |      |     |     |     |     |     |     |     |     |     |     |     |
ST-HAB-H     |      |     |     |     |     |     |     |     |     |     |     |     |
  
----
## Life Support Details:
* Supplies = 0.001t each (1kg), consumed at 2.7/hour.
  * 2.7u / 0.0027t hour
  * 16.2u / 0.0162t day
  * 486u / 0.486t month (30 k-days)
  * 5832u / 5.832t year (12 k-months)
* Recyclers offer a flat percentage discount for a specified # of kerbals; they do not effect K's beyond their 'capacity'.
* Habitation:
  * Habitation calculated in K-months.  
  * Habitation multipliers stack additively, with a base of 1
  * Total habitation value is the sum of K-months * the sum H-mult.
