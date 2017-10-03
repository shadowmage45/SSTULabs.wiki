## Mod integration patches for suggested game setup

### List of Mods
#### Logistics
* USI-LS
* USI-MKS
  * Modified to not use GroundConstruction
  * Modified to not use Firespitter
* EPL
#### Parts
* Near Future - Spacecraft
* Near Future - Solar/Electrical
* Near Future - Propulsion
* Near Future - Construction
* CryoEngines
* KerbalAtomics
* SSTU
* KerbalFoundries
* WBI-Buffalo Rover (converted to MKS/SSTU modules for converters, fuels, etc)
* OrbitalScience (DMOS)
* Airplanes Plus
  * Modified to not use Firespitter
#### Gameplay
* KIS
* KAS
* MJ
* Community Tech Tree
* RealPlume
* Visual Enhancements
  * SVE using:
    * EVE
    * Scatterer
    * Distant Object Enhancement
#### Dependencies
* Community Resource Pack
* Community Tech Tree
* Community Category Kit
* KSPWheel

### Patches
* Stock Adjustments
  - [ ] Remove Fuel Tanks - all standard round tanks
  - [ ] Remove Engines - all standard stack-mount LFO engines (keep ion, nrv)
* USI-LS Compat
  - [ ] Add LS resources to containers
    - [x] MFT-A
    - [x] MFT-D
    - [x] MFT-S
    - [x] MFT-L
    - [x] MUS
    - [x] SC-A
    - [x] SC-B
    - [x] SC-C
    - [x] SC-E
    - [ ] SC-V
    - [x] LC-POD-X
    - [x] ST-DOS-XXX
    - [x] ST-COS-XXX
    - [x] ST-HAB-XXX
    - [x] ST-CFG-XXX
  - [ ] Add LS modules to crewed parts
    - [ ] SC-A
    - [ ] SC-B
    - [ ] SC-C
    - [ ] SC-E
    - [ ] SC-V
    - [ ] LC-POD-X
    - [ ] ST-DOS-XXX
    - [ ] ST-COS-XXX
    - [ ] ST-HAB-XXX
    - [ ] ST-CFG-XXX
  - [x] Remove extra parts (supply containers)
* USI-MKS
  - [x] Remove all 'kontainers' or convert to a single MFT part with adjustable diameter and textures
  - [ ] Remove GroundConstruction dependency - replace with EPL equivalent modules and functionality
    * Ranger_Workshop
    * Tundra_AssemblyPlant
    * Tundra_Workshop250
  - [ ] Convert USI rovers/wheels/legs to use KSPWheel
  - [ ] Remove Firespitter from all parts, replace with SSTU equivalent modules
    * KER_Adapter
    * KER_Crate
    * KER_Tank
    * KER_WheelBay
    * KER_WheelBay_Short
    * MKS_EL_OrbitalDock
    * Ranger_ISM
    * Tundra_ISM
* EPL Compat
  - [ ] Remove all EPL tanks/containers
  - [ ] Convert EPL to use mat kits / spec parts setup
  - [ ] Add EPL workshop to crewed parts
  - [ ] Add EPL resources to SSTU containers / MFT parts
* Near Future
  - [ ] Convert Construction series into modular part / MFT / Cargo-bay / truss setup.
    - [ ] Octo
    - [ ] Hex
    - [ ] Square
    - [ ] Annular
  - [ ] Remove KerbalAtomics/CryoEngines fuel tanks (or convert to MFT)
  - [ ] Convert CryoEngines to use SSTU Engine Clustering
  - [ ] Convert NF Propulsion to use SSTU Engine Clustering
  - [ ] Convert NF Launch Vehicles to use SSTU Engine Clustering
  - [ ] Convert legs/wheels to use KSPWheel
* KerbalFoundries
  - [ ] USI - Konstruction
  - [ ] Stock Conversion patch
  - [ ] WBI - Buffalo Patch
  - [ ] KRE - https://forum.kerbalspaceprogram.com/index.php?/topic/138871-13-kre-kerbal-reusability-expansion/