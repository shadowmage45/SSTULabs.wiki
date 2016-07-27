## Goal:
Reduction of part count for stations, to enable them to actually be useful as stations rather than slideshows.

Ideally an ISS-type station should be able to be reduced to <30 parts total.  This should leave plenty of room to have a few other reasonable part-count vessels docked at it without resulting in undesirable drops in frame-rate.

### Observations:
A large majority of the part-count used in stations comes not from the 'core' modules of the station, but in all of the adapters, docking ports, solar panels, and structural parts needed to make a nice looking station.

### Largest users of part-count for an ISS styled station:
* Each 'module' requires at least one adapter and one docking port on each end.  That is 4 unnecessary parts per module.  The adapters could be included in a modular fashion E.G. the MFT tanks.  The docking ports unfortunately cannot be integrated if any sort of modularity is used.
* Solar panels - The ISS has ~12 solar panels, 8 being the wing arrays, the other 4 belonging to the Russian modules.
* Docking Hubs - each hub generally consists of a hub part + 5-6 docking ports.  These could easily be combined into a single docking-hub part.  Net reduction of 4-5 parts per hub.

### Condensed ISS part list:
* 2 x Quad Solar Wing Truss Segment - Contains 4 of the 'wing' style solar panels, and two radiator panels.
* 2 x Structural Truss Segment - form the 'core' of the station; each solar truss is mounted to the open ends of these two structural trusses.
* 2 x Large Radiator Panels
* 2 x DOS styled station core modules (Zvezda, Zarya)
* 3 x Docking Hub (Unity, Tranquility, Harmony)
* 5 x Lab/Hab (Destiny, Columbus, Kibo, Leonardo, JEM ELM-PS)
* 1 x Cuppola
* 1 x Dedicated Airlock (Quest)
* Total Part Count: 18, not including various experiment packages and logistics bits (ESP, ELC, PMA, MRM), or docking ports
* Docking ports will be >50% of the part-count for said station.
* Prototype testing station came in at ~65 parts when stand-alone docking ports were used.  Can be further reduced through the use of multi-docking hubs for the USOS nodes, and for the ROS module top caps.


----
## Planned Parts (**bold** denotes prototype available)
* DOS Based Modules - Dockable Orbital Segment
  * **ST-DOS-A** - Service Module (bottom cylinder)
  * **ST-DOS-B** - Habitation Module (full tapered)
  * **ST-DOS-C** - TKS Service Module - Lab/Hab Combo (short tapered)
  * **ST-DOS-D** - Lab Module (bottom tapered)
  * **ST-DOS-E** - Storage Module (straight cylinder)
  * **ST-DOS-F** - Entertainment Module (dogbone shaped)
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
  * ST-HAB-T - Inflatable Torus/Centrifuge; 1.25m core, ~2.5m deflated diameter, 10m+ inflated diameter
  * ST-HAB-S - 1.25m x 2.5m -> 2.5m x 2.5m - Soyuz-SM inflatable
* Modular Solar Truss - integrated solar panels and dual-axis sun-tracking (e.g. ISS solar arrays)
  * **ST-MST-A** - 2.5m core, ISS sized panels
* Multi-Docking Hubs
  * ST-HUB-A - Multi-Docking Hub - 0.625m ports
  * ST-HUB-B - Multi-Docking Hub - 0.625m / 1.25m mix
  * ST-HUB-C - Multi-Docking Hub - 1.25m ports
  * ST-HUB-D - Multi-Docking Hub - 2.5m / 1.25m mix
  * ST-HUB-E - Multi-Docking Hub - 2.5m ports
* Solar Panels
  * **ST-GEN-DSP-DOS-S** - Deployable Solar Panel
  * **ST-GEN-DSP-DOS-M** - Deployable Solar Panel
  * **ST-GEN-DSP-DOS-L** - Deployable Solar Panel
  * **ST-GEN-DSP-ISS** - Deployable Solar Panel
* **ST-GEN-WDP** - Welding Docking Port
* ShipCore - Series D
  * SC-D-CM - VA Capsule (parachutes, docking port, heat-shield)
  * SC-D-SM - VA orbital engines
  * SC-D-LAS - VA Launch Abort System
* Shipyards / Construction Yards
  * ST-MSY-A - Modular Shipyard - Small
  * ST-MSY-B - Modular Shipyard - Medium
  * ST-MSY-C - Modular Shipyard - Large
* Modular Torus
  * ST-MTS-A - Modular Torus Storage/Docking, static
  * ST-MTS-B - Modular Torus Habitation, centrifuge/animated?