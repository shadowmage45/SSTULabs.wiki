### General Development Timeline

#### Current/WIP:
* Recoloring changes for current SC pods (SC-A/B/C/E)
  * SC-E (shuttle) textures need reworked.  What a nightmare...
* ModularRCS PartModule -- scalable RCS ports w/ fuel type selection and structural-stand-off selection
  * Module mostly working, needs more models added for stand offs
* Vertical LanderCore refresh
  * Update geometry on pods - few more details, add recoloring support
  * One new pod -- vertical Altair version - ~2.5m cylindrical lander pod
  * New fuel tanks - new models, new textures
    * Three (four?) variants
      * Skeletal - Solid
      * Skeletal - Hollow
      * Paneled - Solid
      * Paneled - Hollow
    * Each body variant style will have its own adapter selection
    * Can re-use meshes between hollow and solid variants by swapping to new AO bake
    * Will require additional support in the MFT module for 'adapters-by-variant', where the adapter selection will be determined by the current body variant.
  * Rework model-switch system for easier-to-use system/more reliable system (used on pods)  

#### Upcoming
* Mod integration patches
  * USI-LS
  * USI-MKS/UKS
  * NearFuture
  * EPL
* New SC pods
  * SC-M - Mercury
  * SC-G - Gemini
  * SC-D1 - Dragon1
  * SC-D2 - Dragon2 
* Horizontal LanderCore new parts
  * Pods, SM, LM, Fuel Tanks
* Probe Core or Service Module selection
  * Selection of probe-cores with integrated features
    * Fuel capacity, RCS(selection), solar panels(selection), probe core, SAS, antenna?
  * Selection of service modules with integrated features
    * Fuel capacity, RCS(selection), solar panels (selection) -or- fuel cell, SAS, antenna?, other?