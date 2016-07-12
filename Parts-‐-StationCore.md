A series of parts dedicated to allowing for the creation of low-part-count stations.

## Parts Concepts
* **Orbital Shipyard** - Deployable EPL shipyard part. 2.5m stowed form-factor, expands to 5m+ 'construction' area.  Will likely be very similar to the UKS shipyard part... but easier to launch due to smaller size.  Mass will likely be very similar; the thing should be heavy... but nobody needs 3.75m payloads.  Ideally would be able to have a 'small', 'medium', and 'large' shipyard part with each having a maximum size (mass) of craft it can construct.

* Multi-axis Solar Panel Truss Segment (large truss with 2 or 4 solar panels, whole truss rotates for second axis of sun-tracking).  May have deployable radiators on the non-solar-panel equipped sides?
* Multi-docking port-equipped parts - most/all parts will come pre-equipped with docking nodes
* Multi-docking-truss segment - pre-built truss segment equipped with multiple docking ports - for expansion of the station or docking ships.
* Welding docking Port - when two welding docking ports are 'docked' together and the 'weld' button is pressed, they will remove themselves from the vessel.  These are intended to cut-down on the number of docking ports needed just to build any multi-part station.
  * Check out RoverDudes welded docking port code, but with some changes:
  * Docking ports will start in a 'non-locked' setup, due to animated colliders not allowing it to fully dock/engage until the animation is triggered.  At this point it would be held together by magnetics only.  This would allow you to line it up rotation-wise.
  * Once the retract animation is triggered, the stock docking port code will handled the docking of the two vessels.
  * During this step, the docking ports will retract to sit flush against the part/node they are mounted on;  this is so that the two parts-to-be-connected will be flush against eachother when the docking ports are retracted.
  * Once fully retracted, and the two vessels are docked as one, the welding code will kick in to remove the docking port parts and fix the part hierarchy for the remaining parts.
  * Once a successful dock
* Sytlized habitation, storage, power(command?), and science modules.

## Modular Station Parts
* **Inflatable Hab** - See Bigelow Aerospace / Boeing inflatable modules.  Should be a modular/resizable part
* **Inflatable Torus** - Basic habitation ring, e.g. UKS Hab Ring.
* **Rigid Torus** - Hab, Storage, and Lab versions.  Modular in so much that you can resize and select various model part diameters.
  * Will require plugin adaption/creation to handle this part

## To Investigate:
* Module-switch capability -- mandatory for any of these parts.
* Can crew capacity on a part be changed @ runtime?
* Can IVA models be added/removed/changed @ runtime?