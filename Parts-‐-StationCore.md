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
## Unvalidated Parts Concepts
* **Multi-docking-port-truss segment** - pre-built truss segment(s) equipped with multiple docking ports.  Basically a docking 'hub' that can be added to existing stations.  May have some modularity to it for swapping the length of the structural arm it is attached to (no arm, short arm, long arm).
* **Inflatable Torus** - Basic habitation ring/centrifuge, e.g. UKS Hab Ring / Porkjets' Centrifuge model.
  * Will require additional support for the rotation; can... potentially... use a custom looping animation, but will require adding looped-animation support to the animation stuff.  Alternatively, may just make a simple module that rotates things around a specified axis at a specified speed and have that hook into check for animation status to determine if it should play or not.
* **Rigid Torus** - Non-animated Storage part.  Intended to be constructed in-orbit through EPL as it will be non-deployable and far too large to launch on a standard rocket.  Modular in so much as that you can select the adapters for the top and bottom.  May include modular torus section selection as well.  May include docking ports around the circumference (if single model -- multi-model/modular prevents docking ports)
* **Orbital Shipyard** - Deployable EPL shipyard part. 2.5m stowed form-factor, expands to 5m+ 'construction' area.  Will likely be very similar to the UKS shipyard part... but easier to launch due to smaller diameter.  Mass will likely be very similar; the thing should be heavy... but nobody needs 3.75m payloads.  Ideally would be able to have a 'small', 'medium', and 'large' shipyard part with each having a maximum size (mass) of craft it can construct.
  
----
## Planned Parts (* denotes prototype available)
* DOS Based Modules - Dockable Orbital Segment
  * *ST-DOS-A - Service Module (bottom cylinder)
  * *ST-DOS-B - Habitation Module (full tapered)
  * *ST-DOS-C - TKS Service Module - Lab/Hab Combo (short tapered)
  * *ST-DOS-D - Lab Module (bottom tapered)
  * *ST-DOS-E - Storage Module (straight cylinder)
  * *ST-DOS-F - Entertainment Module (dogbone shaped)
* USOS Based Modules - Combinable Orbital Segment
  * *ST-COS-HAB-S - Habitat (short)
  * *ST-COS-HAB-M - Habitat (medium)
  * *ST-COS-HAB-L - Habitat (long)
  * ST-COS-LAB-S - Lab (short)
  * *ST-COS-LAB-M - Lab (medium)
  * ST-COS-LAB-L - Lab (long)
  * ST-COS-STR-S - Storage (short)
  * ST-COS-STR-M - Storage (medium)
  * ST-COS-STR-L - Storage (long)
* TRANSHAB Based Modules - Inflatable Habitat/Lab modules
  * *ST-HAB-A - 2.5m x 4.5m -> 5m x 5m - Inflatable Hab Module (BA330?)
  * *ST-HAB-B - 3.75m x 5m -> 7.5m x 6m - Large Inflatable Hab Module (BA550?)
  * *ST-HAB-C - 5m x 8m -> 10m x 10m - ExLarge Inflatable Lab/Hab Combo Module (BA2300?)
* Modular Solar Truss 
  * ST-MST-A - 1.25m core, gigantor-sized panels
  * ST-MST-B - 1.875m core, DOS sized panels
  * *ST-MST-C - 2.5m core, ISS Style extra-large Solar truss, swappable end-caps/adapters
  * ST-MST-D - 3.75m core, ISS sized panels
* Multi-Docking Hubs
  * ST-HUB-A - Multi-Docking Hub - 0.625m ports
  * ST-HUB-B - Multi-Docking Hub - 0.625m / 1.25m mix
  * ST-HUB-C - Multi-Docking Hub - 1.25m ports
  * ST-HUB-D - Multi-Docking Hub - 2.5m / 1.25m mix
  * ST-HUB-E - Multi-Docking Hub - 2.5m ports
* Solar Panels
  * ST-GEN-DSP-1 - Deployable Solar Panel (DOS-1)
  * ST-GEN-DSP-2 - Deployable Solar Panel (DOS-2)
  * ST-GEN-DSP-3 - Deployable Solar Panel (DOS-3)
  * *ST-GEN-DSP-4 - Deployable Solar Panel (ISS)
* *ST-GEN-WDP - Welding Docking Port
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
  * ST-MTS-B - Modular Torus Habitation, centrifuge/animated