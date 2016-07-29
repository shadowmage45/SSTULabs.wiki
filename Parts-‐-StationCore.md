## Goal:
Reduction of part count for stations, to enable them to actually be useful as stations rather than slideshows.

Ideally an ISS-type station should be able to be reduced to <30 parts total.  This should leave plenty of room to have a few other reasonable part-count vessels docked at it without resulting in undesirable drops in frame-rate.

### Observations:
A large majority of the part-count used in stations comes not from the 'core' modules of the station, but in all of the adapters, docking ports, solar panels, and structural parts needed to make a nice looking station.

### TODO for prototypes:
* Add hatches to all crewed parts (HAB, DOS, COS)
* Adapters for truss segments; need multiple adapter sizes for the trusses.
* Add rigid torus model(s)
* Add shipyard model(s)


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
  * **ST-HAB-D** - 1.25m -> 2.5m dome
  * **ST-HAB-E** - 10m torus
  * **ST-HAB-F** - 10m torus
  * **ST-HAB-G** - 10m torus
  * **ST-HAB-H** - 10m torus
* Modular Solar Truss - integrated solar panels and dual-axis sun-tracking (e.g. ISS solar arrays)
  * **ST-MST-A** - 2.5m core, ISS sized panels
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
  * SC-D-CM - VA Capsule (parachutes, docking port, heat-shield)
  * SC-D-SM - VA orbital engines
  * SC-D-LAS - VA Launch Abort System
* Shipyards / Construction Yards
  * ST-MSY-A - Modular Shipyard - Small
  * ST-MSY-B - Modular Shipyard - Medium
  * ST-MSY-C - Modular Shipyard - Large
* Modular Torus
  * ST-MTS-A - Modular Torus Storage/Docking, static