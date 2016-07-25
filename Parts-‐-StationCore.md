## Goal:
Reduction of part count for stations, to enable them to actually be useful as stations rather than slideshows.

Ideally an ISS-type station should be able to be reduced to <30 parts total.  This should leave plenty of room to have a few other reasonable part-count vessels docked at it without resulting in undesirable drops in frame-rate.

### Observations:
A large majority of the part-count used in stations comes not from the 'core' modules of the station, but in all of the adapters, docking ports, solar panels, and structural parts needed to make a nice looking station.

### Largest users of part-count for an ISS styled station:
* Each 'module' requires at least one adapter and one docking port on each end.  That is 4 unnecessary parts per module.  The adapters could be included in a modular fashion E.G. the MFT tanks.  The docking ports could also be included as modular selections for the core parts, or allow for use of the welded docking ports for more permanent and stable constructions.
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
* Total Part Count: 18, not including various experiment packages and logistics bits (ESP, ELC, PMA, MRM)
  

----
## Parts Concepts
* **Welding docking Port** - when two welding docking ports are 'docked' together and the 'weld' button is pressed, they will remove themselves from the vessel.  These are intended to cut-down on the number of docking ports needed just to build any multi-part station, to reduce wobbles from excess docking port joints, and cut down on the part-count of a finished station (you just won't be able to undock/decouple modules from the finished article).
* **Multi-axis Solar Panel Truss Segment** - large truss with 2 or 4 solar panels, whole truss rotates for second axis of sun-tracking, e.g. the ISS solar panel trusses.  May have deployable radiators on the non-solar-panel equipped sides?  Will likely only be available in a single size (2.5m), and will be based on the NF-OctoTruss form factor for compatibility.
* **Inflatable Hab** - See Bigelow Aerospace / Boeing inflatable modules.  Possibly 2-3 different lengths with varying crew capacity and/or integrated labs or storage.
* **Inflatable Torus** - Basic habitation ring, or storage?, e.g. UKS Hab Ring.  Is this even needed given the UKS one exists?
* **Multi-docking-port-truss segment** - pre-built truss segment(s) equipped with multiple docking ports.  Basically a docking 'hub' that can be added to existing stations.  May have some modularity to it for swapping the length of the truss arm it is attached to.
* **Rigid Torus** - Storage part.  Intended to be constructed in-orbit through EPL as it will be non-deployable and far too large to launch on a standard rocket.  Modular in so much that you can resize and select various model part diameters and adapters from the core.  May have integrated docking ports along its circumference.  May or may not be an animated part.
* **Orbital Shipyard** - Deployable EPL shipyard part. 2.5m stowed form-factor, expands to 5m+ 'construction' area.  Will likely be very similar to the UKS shipyard part... but easier to launch due to smaller diameter.  Mass will likely be very similar; the thing should be heavy... but nobody needs 3.75m payloads.  Ideally would be able to have a 'small', 'medium', and 'large' shipyard part with each having a maximum size (mass) of craft it can construct.
  
----
## Planned Parts
* DOS Based Modules - Dockable Orbital Segment
  * ST-DOS-A - Service Module (bottom cylinder)
  * ST-DOS-B - Habitation Module (full tapered)
  * ST-DOS-C - TKS Service Module - Lab/Hab Combo (short tapered)
  * ST-DOS-D - Lab Module (bottom tapered)
  * ST-DOS-E - Storage Module (straight cylinder)
  * ST-DOS-F - Entertainment Module (dogbone shaped)
* USOS Based Modules - Combinable Orbital Segment
  * ST-COS-A - Habitat (short)
  * ST-COS-B - Lab (short)
  * ST-COS-C - Storage (short)
  * ST-COS-D - Habitat (long)
  * ST-COS-D - Lab (long)
  * ST-COS-F - Storage (long)
* TRANSHAB Based Modules - Inflatable Habitat/Lab moduels
  * ST-HAB-A - 2.5m x 4.5m -> 5m x 5m - Inflatable Hab Module (BA330?)
  * ST-HAB-B - 3.75m x 5m -> 7.5m x 6m - Large Inflatable Hab Module (BA550?)
  * ST-HAB-C - 5m x 8m -> 10m x 10m - ExLarge Inflatable Lab/Hab Combo Module (BA2300?)
* Modular Solar Truss 
  * ST-MST-A - 1.25m core, gigantor-sized panels
  * ST-MST-B - 1.875m core, DOS sized panels
  * ST-MST-C - 2.5m core, ISS Style extra-large Solar truss, swappable end-caps/adapters
  * ST-MST-D - 3.75m core, ISS sized panels
* ST-HUB-A - Multi-Docking Hub
* ST-HUB-B - Multi-Docking Hub
* ST-HUB-C - Multi-Docking Hub
* ST-MTS-A - Modular Torus Storage/Docking, static
* ST-MTS-B - Modular Torus Habitation, centrifuge/animated
* ST-MSY-A - Modular Shipyard - Small
* ST-MSY-B - Modular Shipyard - Medium
* ST-MSY-C - Modular Shipyard - Large
* ST-GEN-WDP - Welding Docking Port
* ST-GEN-DSP-1 - Deployable Solar Panel (DOS-1)
* ST-GEN-DSP-2 - Deployable Solar Panel (DOS-2)
* ST-GEN-DSP-3 - Deployable Solar Panel (DOS-3)
* ST-GEN-DSP-4 - Deployable Solar Panel (ISS)
* SC-D-CM - VA Capsule (parachutes, docking port, heat-shield)
* SC-D-SM - VA orbital engines
* SC-D-LAS - VA Launch Abort System

  
----
## (Semi) Modular Parts
Intended as low part-count station cores, many should be able to function independently as single/low part count stations, though obviously can be combined for increased functionality and capacity.

Currently two variants are planned; the first based on the Russian DOS/FGB modules, the second being based on the ISS-USOS modules.

### Modular Part Composition
* 3 Segmented modular part
  * Top - Top adapter.  Simple structural adapter, no additional functionality.
  * Core - Main storage, hab and/or lab.  Most will include RCS and solar panels if applicable.
  * Bottom - Bottom adapter.  May include engines if applicable.

### Semi-Modular Parts Concepts:
* DOS based Modular Station Cores
  * 6 distinct parts, one for each core type
  * swappable top and bottom adapters
  * 2.5m maximum core diameter
  * 1.875m upper diameter, 1.875m, 1.25m or 0.625m top adapter.
  * 2.5m, 1.875m, 1.25m or 0.625m bottom adapter with integrated OMS
  * Integrated RCS, OMS, Solar Panels, Antenna
* USOS based Modular Station Cores
  * 6 core variants of different lengths and capacities
  * 2.5m maximum core diameter
  * swappable top and bottom adapters
* HAB based Modular Station Cores
  * 3 core variants of different core and inflated diameters
  * swappable top and bottom adapters
* Modular Torus
  * Selectable core diameter
  * swappable top and bottom adapters for core
  * Selectable torus outer diameter (at least a few model variants available?)
  * Selectable torus 'cylinder' diameter ?