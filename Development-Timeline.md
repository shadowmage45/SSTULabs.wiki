### General Development Timeline
The given parts are scheduled for creation during the update sequence for the given version numbers.  Generally the version number will be considered finished/complete when all parts/changes from this list have been completed.

* 0.4.32 - Re-add SC-E parts (after working wheel system is available).  Initial 'stable public release' after it wheel stuff is available (if ever).
  * **SC-ENG-LR-81-8048**
  * **SC-ENG-LR-81-8096**
  * **SC-ENG-LMAE**
  * **SC-ENG-LMDE**
  * SC-E Series Re-Introduction.
    * This is awaiting a working wheel system.
  * Craft Files - 
    * Selection of SSTU-central craft files for SC-A/B/C/E series parts.
    * Generic lifters for various tech-levels and payload sizes/masses.
* 0.5.xx - Initial station and structural parts.  Trusses, cargo bays, solar-panels, welding docking port, generic containers (MFT with new models).
  * **SC-ENG-SuperDraco** - Micro UDMG engine, high-thrust for its small size.  Replacement for removed lander-core engines.
  * **SC-GEN-MCB-A - Modular Cargo Bay - Saddle Truss.  Integrated Fairings.  Various Adapters/end-caps available**.
  * SC-GEN-MCB-B - Modular Cargo Bay - Round, Hinged.  Various Adapters/end-caps available.
  * SC-GEN-MCB-C - Modular Cargo Bay - Round, Rotating.  Various Adapters/end-caps available.
  * ST-GEN-MTS-A - Modular Torus - Storage.  Various options for torus outer diameter, torus ring diameter, central hub diameter.  Storage volume dependent upon models/modules selected.
  * ST-GEN-MTS-B - Modular Torus - Habitation.  Various options for torus outer diameter, torus ring diameter, central hub diameter.  Habitation value dependent upon models/modules selected.
    * How to handle dynamic IVA assignment for such a setup?  Cannot readily combine IVA models, so each habitation count will require its own IVA layout.
  * ST-GEN-MST-A - Modular Structural Truss - Round (uses saddle truss geometry, but fully enclosed).  Various Adapters/end-caps available.
  * ST-GEN-MST-B - Modular Structural Truss - Octagonal.  Various Adapters/end-caps available.
  * ST-GEN-MST-C - Modular Structural Truss - Octo-Truss.  Near-Future compatible truss segments.  Various Adapters/end-caps available.
  * ST-GEN-MST-D - Modular Structural Truss - Hexa-Truss.  Near-Future compatible truss segments.  Various Adapters/end-caps available.
  * ST-GEN-MSP-A - Dual-axis-tracking solar panel truss segment.  Can switch central core type for different truss layouts.
    * Will require custom plugin for handling of the solar panel module updates when the models are changed/swapped/moved.  Could mostly use the MFT module with slight adaption to handle the actual panels.
    * Can have multiple panel aesthetic options?
    * Can allow for scaling of the structural parts while leaving solar panels at default scale?
  * ST-GEN-MDP-A - Multi-Docking Port truss segment - 5-way.  Various body options, 5 docking ports included.
    * Unsure how to best handle the modularity of it; due to stock module-handling limitations, each variant with different number of docking ports needs to be its own part.  The geometry/models of the ports can be moved around, but the number of ports must correspond to the # of modules defined in the part.cfg file.
  * ST-GEN-WDP-A - Welding Docking Port.  
    * Resizable docking port with integrated 'welding' functionality.  Use these docking ports to permanently join segments of a station or craft together.  Once docked/coupled and the 'weld' function is used, the docking port parts will be removed from the vessel part-tree, and the parts on either end of the docking ports will be joined.
* 0.6.xx - 
* 0.7.xx - 
* 0.8.xx - 
* 0.9.xx - 
* 1.0.xx - 