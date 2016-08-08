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
* LVOL - EC/Life Support/Configurable Volume
* MASS - Total mass of the fully loaded part regardless of if stock or using LS

Part Name    | VOL    | SVOL | HVOL | PVOL | LVOL | MASS | DMASS | ISP |  dV  |
-------------|--------|------|------|------|------|------|-------|-----|------|
ST-DOS-COM   |   23.0 |  3.0 | 15.2 |  1.8 |  3.0 |  8.0 |   5.7 | 291 |  925 |
ST-DOS-HAB   |   23.0 |  3.0 | 15.2 |  1.8 |  3.0 |  8.0 |   5.7 | 291 |  925 |
ST-DOS-LAB   |   23.0 |  3.0 | 15.2 |  1.8 |  3.0 |  8.0 |   5.7 | 291 |  925 |
ST-DOS-STR   |   23.0 |  3.0 | 15.2 |  1.8 |  3.0 |  8.0 |   5.7 | 291 |  925 |
ST-DOS-PWR   |   23.0 |  3.0 | 15.2 |  1.8 |  3.0 |  8.0 |   5.7 | 291 |  925 |
ST-DOS-TKS   |   15.7 |  2.0 |  9.8 |  1.3 |  2.6 |  5.2 |   3.6 | 291 | 1021 |
ST-DOS-FEM   |   23.0 |  3.0 | 15.2 |  1.8 |  3.0 |  8.0 |   5.7 | 291 |  925 |
ST-COS-HAB-S |    9.7 |    1 |  5.7 |  0.0 |  3.0 |  3.2 |   3.2 |   0 |    0 |
ST-COS-HAB-M |   17.0 |    2 |  9.0 |  0.0 |  6.0 |  3.9 |   3.9 |   0 |    0 |
ST-COS-HAB-L |   24.3 |    3 | 12.3 |  0.0 |  9.0 |  4.6 |   4.6 |   0 |    0 |
ST-COS-LAB-S |    9.7 |    1 |  5.7 |  0.0 |  3.0 |  4.1 |   4.1 |   0 |    0 |
ST-COS-LAB-M |   17.0 |    2 | 10.5 |  0.0 |  4.5 |  5.2 |   5.2 |   0 |    0 |
ST-COS-LAB-L |   24.3 |    3 | 15.3 |  0.0 |  6.0 |  6.5 |   6.5 |   0 |    0 |
ST-HUB-COS   |    5.0 |  1.0 |  2.0 |  1.0 |  1.0 |  4.9 |   3.9 |   0 |    0 |
ST-HAB-A     |   86.0 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-B     |  292.0 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-C     |  691.0 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-D     |    9.2 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-E     |  114.0 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-F     |  400.0 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-G     | 1068.0 |      |      |      |      |      |       |   0 |    0 |
ST-HAB-H     | 2736.0 |      |      |      |      |      |       |   0 |    0 |

### Stock Module Stats and Functions
* Part Name
* Crew - crew capacity as # of seats on the part; may not actually support that many when LS is installed
* SAS - Stock SAS level for part (MJ included on all if installed)
* LAB - Grade of lab; 0 denotes no lab, 1-3 are varying grades (higher/faster return)
* SOL - Integrated solar panel output in EC/S
* EC - Stock battery capacity
* RCS - kn/thruster for RCS output
  
Part Name    | Crew | SAS | LAB | SOL | EC  | RCS |
-------------|------|-----|-----|-----|-----|-----|
ST-DOS-COM   | 3    | 3   | 0   |     |     |     |
ST-DOS-HAB   | 3    | 1   | 0   |     |     |     |
ST-DOS-LAB   | 3    | 1   | 3   |     |     |     |
ST-DOS-STR   | 3    | 1   | 0   |     |     |     |
ST-DOS-PWR   | 3    | 1   | 2   |     |     |     |
ST-DOS-TKS   | 2    | 3   | 1   |     |     |     |
ST-DOS-FEM   | 3    | 1   | 0   |     |     |     |
ST-COS-HAB-S | 2    | 0   | 0   |     |     |     |
ST-COS-HAB-M | 4    | 0   | 0   |     |     |     |
ST-COS-HAB-L | 6    | 0   | 0   |     |     |     |
ST-COS-LAB-S | 2    | 0   | 1   |     |     |     |
ST-COS-LAB-M | 3    | 0   | 2   |     |     |     |
ST-COS-LAB-L | 4    | 0   | 3   |     |     |     |
ST-HUB-COS   |      | 0   | 0   |     |     |     |
ST-HAB-A     |      |     |     |     |     |     |
ST-HAB-B     |      |     |     |     |     |     |
ST-HAB-C     |      |     |     |     |     |     |
ST-HAB-D     |      |     |     |     |     |     |
ST-HAB-E     |      |     |     |     |     |     |
ST-HAB-F     |      |     |     |     |     |     |
ST-HAB-G     |      |     |     |     |     |     |
ST-HAB-H     |      |     |     |     |     |     |

### USI-LS Part Stats and Functions
* SOL - EC/S output from integrated solar panels
* EC  - Kerbal-days of battery capacity
* SUP - Kerbal-days of supplies
* REC - Recycler percent / capacity
* CON - Converter output in kerbal-days / day
* HAB - Habitation duration value
* MLT - Habitation multiplier
  
Part Name    | Crew | SOL | EC  | SUP | REC  | CON | HAB | MLT |
-------------|------|-----|-----|-----|------|-----|-----|-----|
ST-DOS-COM   | 3    |     |     | 60  | 25/2 | 0   | 60  | 0   |
ST-DOS-HAB   | 3    |     |     | 120 | 50/2 | 1   | 120 | 0.5 |
ST-DOS-LAB   | 3    |     |     | 60  | 65/2 | 0   | 60  | 0   |
ST-DOS-STR   | 3    |     |     | 120 | 50/2 | 1   | 60  | 0   |
ST-DOS-PWR   | 3    |     |     | 60  | 65/2 | 0   | 60  | 0   |
ST-DOS-TKS   | 2    |     |     | 60  | 50/2 | 0   | 60  | 0   |
ST-DOS-FEM   | 3    |     |     | 120 | 75/2 | 2   | 60  | 1.5 |
ST-COS-HAB-S | 2    |     |     | 60  |      |     | 120 |     |
ST-COS-HAB-M | 4    |     |     | 120 |      |     | 120 |     |
ST-COS-HAB-L | 6    |     |     | 180 |      |     | 120 |     |
ST-COS-LAB-S | 2    |     |     | 60  |      |     | 60  |     |
ST-COS-LAB-M | 3    |     |     | 90  |      |     | 60  |     |
ST-COS-LAB-L | 4    |     |     | 120 |      |     | 60  |     |
ST-HUB-COS   |      |     |     | 0   |      |     | 25  |     |
ST-HAB-A     |      |     |     |     |      |     |     |     |
ST-HAB-B     |      |     |     |     |      |     |     |     |
ST-HAB-C     |      |     |     |     |      |     |     |     |
ST-HAB-D     |      |     |     |     |      |     |     |     |
ST-HAB-E     |      |     |     |     |      |     |     |     |
ST-HAB-F     |      |     |     |     |      |     |     |     |
ST-HAB-G     |      |     |     |     |      |     |     |     |
ST-HAB-H     |      |     |     |     |      |     |     |     |

### UKS/EPL Part Stats
Part Name    | Crew | WRK | LIV | EPF |
-------------|------|-----|-----|-----|
ST-DOS-COM   | 3    | 1   | 1   | 1   |
ST-DOS-HAB   | 3    | 0   | 2   | 1   |
ST-DOS-LAB   | 3    | 0   | 1   | 1   |
ST-DOS-STR   | 3    | 2   | 1   | 2   |
ST-DOS-PWR   | 3    | 0   | 1   | 1   |
ST-DOS-TKS   | 2    | 1   | 1   | 1   |
ST-DOS-FEM   | 3    | 1   | 1   | 1   |
ST-COS-HAB-S | 2    | 1   | 1   | 1.2 |
ST-COS-HAB-M | 4    | 2   | 2   | 1.4 |
ST-COS-HAB-L | 6    | 3   | 3   | 1.6 |
ST-COS-LAB-S | 2    | 0   | 1   | 1   |
ST-COS-LAB-M | 3    | 1   | 1   | 1   |
ST-COS-LAB-L | 4    | 1   | 2   | 1   |
ST-HUB-COS   | 1?   | 0   | 0   | 1   |
ST-HAB-A     |      |     |     | 1   |
ST-HAB-B     |      |     |     | 1   |
ST-HAB-C     |      |     |     | 1   |
ST-HAB-D     |      |     |     | 1   |
ST-HAB-E     |      |     |     | 1   |
ST-HAB-F     |      |     |     | 1   |
ST-HAB-G     |      |     |     | 1   |
ST-HAB-H     |      |     |     | 1   |

----
## Life Support Details:
* Supplies = 0.001t each (1kg), consumed at 2.7/hour.
  * 2.7u / 0.0027t hour
  * 16.2u / 0.0162t day
  * 486u / 0.486t month (30 k-days)
  * 5832u / 5.832t year (12 k-months)
* EC
  * 0.01 / s
  * 0.6 / m
  * 36 / h
  * 216 / k-day
  * 6480 / k-month
* Recyclers offer a flat percentage discount for a specified # of kerbals; they do not effect K's beyond their 'capacity'.
* Habitation:
  * Habitation calculated in K-months.  
  * Habitation multipliers stack additively, with a base of 1
  * Total habitation value is the sum of K-months * the sum H-mult.
