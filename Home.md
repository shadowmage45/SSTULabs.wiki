This is the public pre-release site for ongoing development of Shadow Space Technologies Unlimited - Labs Division (SSTU-Labs) parts and plugin code.

The latest pre-release test versions may be found at: https://github.com/shadowmage45/SSTULabs/releases

Please keep in mind that these are test releases. Things may break between releases. There will be bugs. Many things are unfinished and/or unoptimized.

If you would like to contribute to pre-release testing (and get to try things out in their pre-release state), please follow the link above; the most recent test version will be at the top. Please submit issue reports for any problems you encounter via the GitHub issues tracker: https://github.com/shadowmage45/SSTULabs/issues (If you do not report the issue there, it will not be resolved; issues posted in the thread or through PMs will be forgotten about and likely never fixed; so please, do the organized thing and use the bug-tracker).

If you would like to contribute to development in other ways (modeling, texturing, coding, configs, whatever), please send me a PM and we'll see what can be worked out.


Development releases are licensed as All Rights Reserved; you may not redistribute them in any form, altered or unaltered. Public (non-dev) releases will be under a much more liberal license (CC and/or GPL) when they are finished. However, due to previous experiences I have little choice but to use ARR for the development assets and releases. Source code for plugins is included in all releases packs (source may also be found for the most current version at: https://github.com/shadowmage45/SSTU.../master/Source).

Please feel free to post feedback, suggestions, questions, etc regarding development releases and/or any posted previews. Even if you are not on the testing team, I still value your feedback and suggestions.

Please use the bug-tracker for reporting of any issues, bugs, or official feature requests. Bug reports posted in the forums may not ever be seen and/or will likely be forgotten about before they get fixed. You can find the issue tracker at:
https://github.com/shadowmage45/SSTULabs/issues

Current plans are to finish up texturing, IVAs, balance, and configs (and cleaning up any bugs) throughout September, hopefully moving this set of parts from 'public beta' to 'public release' towards the end of September/early October.

Dev preview album (most recent render previews/concept development shots)

Enough with the disclaimers, and onto the parts!

The Parts:
The goal of SSTU is to provide low-part count, CPU-efficient parts for common uses. To this end many of the parts are designed with additional integrated functionality beyond the base functions, for instance integrating RCS ports and engine(s) into a fully fledged service module. I have tried to maintain a stock-compatible appearance, though as I am not an artist or modeler (or at least not very good), how well this has worked out is subject to opinion.


Lander Core
WIP
A series of parts specially crafted to enable low-part-count non-atmospheric lander designs for use in the stock Kerbol system.
This series of parts makes heavy use of a mesh-switching plugin to integrate multiple optional modules (i.e. landing legs, deployable solar panels) into the fuel-tank sections as well as in a few other areas.
Upcoming part additions include:
* Sky crane modules (2, 3, 5m variants)
* Configurable Service modules (2, 3, 5m variants) - will include KIS



Ship Core: Series A (Atlas/Delta Analogue)
WIP - Concept Dev; Will likely be a series of 2.5 and 3.75m low-part-count lifter parts; in the vein of Atlas and Delta-III and Delta-IV rockets.


Ship Core: Series B (SLS Analogue)
Upper Stack finished, lower stack WIP
A series of parts heavily inspired by and based on current NASA - SLS project. Includes representations of SLS upper stack initial configuration, and lifter parts designed in the vein of the lower/core portions. The upper stack is designed to allow for a low-part-count manned orbiter setup, while the lower-stack parts are intended for super-heavy-lift capabilities. Mostly finished, undergoing final testing and balancing/config tweaking. Originally intended to be used on top of 5m KW rocketry parts, this need has been eliminated with the recent addition of 5m lower stage parts.



Ship Core: Series C (Sci-Fi series 1)
Finished (needs balance/config pass)
A series of non-atmospheric parts designed in the vein of many sci-fi spacecraft designs (Babylon 5, Space1999, others). Uses non-standard form factor (1x2.5m + 2x1.25m). Models and texutures are finished. Configs / plugin work is mostly finished, undergoing final testing and balancing.



Ship Core: Series D (Sci-Fi series 2)
WIP - Concept Dev. Intended to be a set of parts to enable large interplanetary transfer vessels. Will be in non-standard form-factor. May include a 'light' and 'heavy' designation for the parts.


Ship Core: Series 0 (Misc Parts)
Miscellaneous parts that do not strictly fit within any dedicated part series. Many of the textures and geometry from this pack are re-used in other part series (radial engines and RCS in SC-C, and RCS in LC parts). Everything here is 'finished', though perhaps not finalized (config wise).



Station Core
Collection of parts to enable massive stations with a low-part count.
WIP Early concept phase - nothing to show yet, no ETA
Concepts include multi-port docking port, and 'welding' docking port (removes itself from vessel when triggered).


Base Core
Collection of parts to enable building large surface based installations with a low part count.
WIP Early concept phase - nothing to show yet, no ETA
Concepts include multi-function/resuorce storage, likely procedural model.


Rover Core
WIP - Concept Dev. Should be a set of parts to enable low-part count manned and probe-based landers in various form-factors. Will likely consist mostly of rover bodies with integrated wheels and utility parts (solar panels, rtg, etc).


The Plugins (PartModules)
TODO - add more info regarding in-use plugins/part-modules as they are finalized (still under development).

SSTUAnimateControlled - Generic animation module intended to be controlled from another partModule. All this does is play the animation on command, manage its persistent state, and inform the controller when it has reached a new state (finished playing forward or backward). This module is used by every other animation-controlling module that I have written. It supports custom animation speeds and animation layers.

SSTUAnimateUsable - A user-interface for the SSTUAnimateControlled module. This module adds right-click options to a parts context menu based upon the specific setup in the modules definition in the part. You can alter names and availability of all right click actions from the part/module config.

SSTULandingLeg - A multi-leg aware landing-leg plugin. Intended to be used by sets of multiple landing legs, such as on the LanderCore parts. Supports a combined deploy animation (through SSTUAnimateControlled) as well as full independent suspension for each leg.

SSTUSolarPanelStatic - A multi-suncatcher-transform aware non-sun-tracking solar panel module. Calculates total output by checking each of the transforms for sun angle and occlusion; used on the Lander Core pods, but could be used nearly anywhere.

SSTUSolarPanelDeployable - A multi-panel deployable and tracking solar panel module. Treats each set of suncatcher/pivot as a separate panel. Calculates total power output by checking each pivot/suncatcher individually. Currently used in LanderCore DSP module and in the SC-B Service Module.

SSTUNodeFairing - A replacement for the stock engine fairing module. Procedurally generates mesh geometry based on parameters in the part config file. Supports multiple fairings on a single part. Supports single or multi-part fairings. Supports auto-node placement (stock engine fairings), or manual user-jettisonable fairings (SC-B-SM side panels). Allows for the user to modify the attach-type for engine fairings (attached/jettison/despawn) to clean up some problems with the stock node fairings when used on top of an interstage petal adapater.

SSTUMeshSwitch - A module capable of swapping the renderable and collidable components of a part. Allows for many part variants to be seen as a single part in the editor. Includes functionality to allow for optionally-enabled modules (such as landing legs, modules must be custom coded to enable the enable/disable behavior) to be included for some mesh variants. Multiple MeshSwitch modules may be present on a part allowing for many different variant combinations when used together. Includes functionality for manipulation of attach nodes, to allow for vastly different mesh configurations in the same part (with caveats). Currently used in Lander Core fuel sections, Lander Core command pods, and Series B - CORE fuel tanks. Can tie into the SSTUResourceSwitch module to switch resources along with the mesh. May be adding texture-swapping capability as well. Will see more uses as development continues.

SSTUResourceSwitch - A module capable of swapping the resources in a part while in the VAB. My be adapted in the future to allow for in-flight reconfiguration of parts (only if designated to allow in-flight reconfiguration). Currently used on Lander Core fuel sections, Lander Core cargo sections, Lander Core command pods, and Series B - CORE fuel tanks.

SSTUDeployableEngine - An engine module that allows for an animation to be played before the engine may be activated. Currently used on Series C Landing Module. Will be used on Lander Core skycrane module(s) in the near future, and possibly other places as development continues.

SSTUAnimateEmissive - A config-defined thermal-emissive animation for engines. Uses curves defined in the config and the current throttle level of an engine to simulate heat buildup and trigger engine glow. Does not rely on actual part temp, so you can have an engine that 'looks' like it runs hot, without actually having the engine overheat and explode things.


Known Issues
IVAs - Many are incomplete. WIP. They'll be finished 'eventually'.   
Please see the Github issues tracker for a complete list of known issues: https://github.com/shadowmage45/SSTULabs/issues


Future Timeline
Mod version:
(no eta on any particular release or feature)
0.3.x
Add SC-B-CORE parts (tanks, engines, SRBs)
0.4.x
Add LC SKY and SM parts
0.5.x
Add initial ST parts (Multi-Docking parts, other large station parts)


The Team:
Special thanks go out to all who are making this add-on possible:

Development:
Shadowmage - Modeling, animation, texturing, plugin code, concept development, and most configs (balance).

Testing, Balance, Feedback, Ideas:
VenomousRequiem - Config Creativity Director, Testing, config development (descriptions), concept development and feedback.
MeCripp - Testing and feedback
_Augustus_ - Testing and feedback
drtedastro - Testing and feedback
riocrokite - Testing and feedback, concept development for part reduction
falken - Testing and feedback

    -if I missed you on this list, sorry! (feel free to send me a PM if you think you deserve a mention in the credits) 

