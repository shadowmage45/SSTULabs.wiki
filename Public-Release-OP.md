Title = [Part][Plugin] SSTU - Productions (Low-part-count Orbiters, Lifters, Landers)
# Shadow Space Technolgies Unlimited - Production Divison

This is the public release thread for SSTU - Productions (Shadow Space Technologies Unlimited - Production Division).  For the development thread for SSTU - Labs please see <insert dev thread link here>.

## Downloads:
The most recent downloads may be found at <insert link to release page>, <insert link to curse page>, and <insert link to KerbalStuff page>.  Please see below for licensing/legal information.

## Dependencies
SSTU requires (but does not bundle) ModuleManager for complete functionality.  It may be found at: http://forum.kerbalspaceprogram.com/threads/55219-1-0-5-Module-Manager-2-6-13-%28November-9th%29-With-more-SHA-and-less-bug-%28Upgrade-!!%29

## Intent and Goals:
The goal of SSTU is to provide a means to design low-part-count fully functional vessels while maintaining compatibility with stock parts and as many stock-balanced mods as possible.  This is accomplished through CPU-friendly parts that incorporate additional functionality beyond the main function for the part, for example including parachutes, transmitters, and RCS into command pods.  To that end, many parts are configurable in the VAB/SPH editors to allow changing geometry, visible meshes, textures, and even swapping in/out additional modules (landing legs, solar panels, etc).

## The Parts:

### Part Series - Ship Core: Series A
A collection of low-mid technology parts, intended to help fill in the lower portion of the career tech tree with low-part-count alternatives for most lifter/orbiter vessel designs.
* 0.625m, 1.25m, 1.875m, 2.5m, 3.75m Customizable Fuel Tanks - available in lengths of 1xDiameter to 8xDiameter.  Many include selectable nosecone / adapter options.  Allows for in-editor switching of the contained resources.  Texture-switching is supported, with several alternate texture sets available.
* Procedural Decoupler - A procedurally created stack-decoupler.  Can change radius, height, and thickness in the editor.  Mass and ejection force depends on current physical parameters.
* Radial Booster Decoupler - A semi-procedural / customizable radial decoupler that includes solid-rocket based separation motors beyond the normal ejection force.  Intended to be used for separation of Solid and Liquid Rocket Boosters.
* Interstage Petal Adapter - A procedurally created interstage petal adapter (Apollo ISA style).  Allows for encapsulating a secondary payload below the primary payload, as the Apollo missions did with the Lunar Modules.  This is a true interstage adapter, where the adapter supports the full weight of the primary payload at the top of the adapter, and also supports the full weight of the secondary payload at the adapter base.  Top and bottom radius and height are all configurable in the VAB.
* High-detail Docking Port - A higher poly alternative for the stock docking port.  Fully compatible with standard 1.25m stock docking ports.
* Radial Materials Experiment - A radially attached version of the Materials Experiment science part.
* RCS ports - 4-nozzle angled, and 5-nozzle flat RCS arrangements.
* 2.5m 3-man Command Pod with integrated transmitter, RCS, Batteries, Fuel Cells, Parachutes, Heat Shield, and Probe-Core.
* 2.5m Service Module with integrated transmitter, RCS, Batteries, SAS, Fuel, Probe-Core and Engines.
* 1.875m 2-man Command Pod with integrated transmitter, RCS, Batteries, Fuel Cells, Parachutes, Heat Shield, and Probe-Core.
* 1.875m Service Module with integrated transmitter, RCS, Batteries, SAS, Fuel, Probe-Core and Engines.

### Part Series - Ship Core: Series B
A collection of upper-range tech parts, mostly larger sizes and diameters.  Intended to complement and expand upon the late-career game through giving larger lifter options (larger payload with fewer parts), and larger orbiter/vessel options (e.g. the 6-kerbal command pod and system).
* 5m and 6.25m Customizable Fuel Tanks - available in lengths of 1xDiameter to 8xDiameter.  Many include selectable nosecone / adapter options.  Allows for in-editor switching of the contained resources.  Texture-switching is supported, with several alternate texture sets available.
* 3.75m Command Pod, Service Module, Launch Abort System - Loosely based on the NASA's upcoming Orion CSM.  Seats 6 Kerbals.  Command Pod includes RCS, SAS, parachutes, heat shield, monopropellant, and basic transmitter.  Service module includes RCS, solar panels, SAS, main engine, monopropellant (both rcs + main engine fuel), and long-range transmitter.
* Modular Upper Stage - An upper-stage fuel tank with customizable diameter, tank height(s), and engine mounting option.  Can configure fuel type in VAB/SPH editor.  Includes RCS for attitude control and ullage purposes.  Also includes fuel-cell functionality for long-duration missions.

### Part Series - Ship Core: Engines
A collection of medium/high detail engines (mostly based on real-world engines).  Pre-built engine clusters are available for all of these engines, ranging from 1-9 engines, with varying engine layout and selectable mounting options.
* F1
* J-2
* F1-B
* RS-25
* RL10A-3
* RL10A-4 (extensible nozzle)
* RL10B-3 (extensible nozzle)
* More to come...

### Part Series - Lander Core
A set of parts specifically designed to enable low-part-count lander solutions for all bodies in the stock solar system.
* Command Pods - ~2.5, ~3.75, and ~5m lightweight command pods (2, 3, 6 kerbal capacity).  Include solar panels, RCS, and short-range transmitters.
* Fuel segments - both solid and hollow, in 2.5, 3.75, and 5m sizes.  Hollow tanks allow for recessed engines as-per Apollo-LM and other recessed designs.
* Engine Clusters - specially shaped/designed low-profile engine clusters for use on landers.  Both ascent and descent engine clusters are available.

### Part Series - Station Core
A set of parts designed for orbital installations, including large multi-axis-tracking solar panel arrays, multi-port docking ports, and torus-shaped storage and habitation parts.
**WIP-Concept**

### Part Series - Base Core
Parts designed for ground-based installations, inflatable parts and rigid-structure geodesic domes.  
**WIP-Concept**

### Part Series - Rover Core
Parts intended for low-part-count rover designs (manned and unmanned), including pre-wheeled rover bodies with selectable wheels.  
**WIP-Concept**

### Part Series - Satellite Core
Intended for low-part-count satellite (and probe) designs.  
**WIP-Concept**


## Notable PartModules
SSTU makes extensive use of custom plugin code to drive all the added functionality and customization of its parts.  Some of the more notable (and externally useful) PartModules include:
### SSTUEngineCluster
Allows for clustering of any engine model; stock, mod-included, or otherwise.  All of the SSTU engine clusters are built with this module.  See the existing engine cluster configs/patches to see how this is done.

### SSTUNodeFairing
Allows for replacement of the stock engine fairing with a procedurally created / adjustable fairing.  Depending upon configuration it can allow for in-editor adjusting of the fairing top/bottom position and radius.


## Legal (Licensing)
SSTU - Productions releases and assets are made available to the public under the the following licenses and terms:
### Assets (Models, textures, config files)
Are released under the Creative Commons - CC-BY-NC-SA license, except where noted below.  Please see the accompanying distribution for the complete text of the CC license.  Generic details may also be found at: https://creativecommons.org/licenses/by-nc-sa/3.0/us/
### Source Code (anything in the Source folders)
Is released under the GPL 3.0 or later license (except where noted below).  Please see the accompanying source and license for the complete text of the GPL license.  Generic details may also be found at: http://www.gnu.org/licenses/gpl-3.0.en.html
#### Licensing Exceptions:
* Editor Custom Part Tab source code <insert link to SSTU source> - derived from (multiple independent sources): <insert link to remote source>, and is released under the license of <insert link to remote project and license>, or <insert secondary remote project and license>, at your option.
* Station Core Truss geometry design is loosely based on the work of Nertea, and his Near-Future Construction set of parts.  It is distributed under the terms of that license <insert link to NF-Construction licensing>.