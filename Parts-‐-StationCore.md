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
* **Modular Station Core** - See below for information on the Modular station parts concepts.

----
## Modular Parts

### Modular Part Composition
* 5 Segmented modular part
  * Top - Top docking hub/top adapter.  May include additional storage capacity
  * Core - Main storage, hab, lab
  * Bottom - Bottom docking hub/bottom adapter.  May include additional storage capacity

### Modular Parts Concepts:
* DOS based Modular Station Core
  * 2.5m maximum exterior diameter
  * Integrated RCS and OMS
  * Many options have integrated solar panels
  * Cores have integrated storage and crew capacity; other options may add additional storage space
  * CORE determines what IVA is used, and if it is a lab or hab
  * TOP options (1.875 -> 1.25 + hubs)
    * single docking port, 1.25m
    * single docking port, 0.625m
    * 3-way docking hub, 1.25m
    * 5-way docking hub, 1.25m
    * 5-way docking hub, mixed 1.25m / 0.625m
    * Angled Solar Truss w/single 1.25m dock
    * Large Antenna Array - no dock/hub
    * Large Telescope Experiment - no dock/hub
  * CORE options (2.5m -> 1.875):
    * FGB - Full Widebody 2.5m - No examples / new part
    * FGB - Bottom Widebody 2.5m - Mir Core / Almaz stations
    * FGB - Upper Widebody 2.5m - No examples / new part
    * FGB - Full Tapered - Kvant2/Piroda/Spektr
    * FGB - Double Tapered - Kristall
    * VA-TKS - Full Tapered, shorter than regular FGB block
  * BOTTOM options (2.5m -> 1.25m / 0.625m)
    * Short 1.25
    * Short 0.625
    * Medium 1.25
    * Medium 0.625
    * Almaz 1.25m (with solar panel)
    * Almaz 0.625m (with solar panel)
    * 2.5m Cylindrical, 1.25m dock
    * 2.5m Cylindrical, 0.625m dock
  * MODELs needed:
    * Deployable Solar Panel - Multiple Variants - added as SUBMODELs to various core parts at different scales.
      * Also made available as stand-alone parts at a single scale
    * CORE modules with integrated RCS (solar are added as SUBMODEL)
    * TOP modules (solar and dock are added as SUBMODEL)
    * BOTTOM modules (solar and dock are added as SUBMODEL)
* USOS based Modular Station Core
  * 
  * TOP options:
    *
  * CORE options:
  * BOTTOM options: