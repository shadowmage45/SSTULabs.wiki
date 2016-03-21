A series of parts dedicated to allowing for the creation of low-part-count stations.

## Parts Concepts
* Multi-axis tracking solar panel truss segment (large truss with 2 or 4 solar panels, whole truss rotates for second axis of sun-tracking)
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
3-7 'base' models, each selectable independently; these could be habs, labs, PDUs, c&c,

## To Investigate:
* Module-switch capability -- mandatory for any of these parts.
* Can crew capacity on a part be changed @ runtime?
* Can IVA models be added/removed/changed @ runtime?