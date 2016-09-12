# SSTU Custom Shaders


### Bumped RGBSpec AO
* DIFF - RGB=Albedo
* SPEC - RGB=Color/intensity
* NRM - RGB=BUMP
* AO - RGB=AO; multiplied color onto DIFF

### Bumped RGBSpec-H AO (same as above, with spec texture alpha channel controlling specular hardness)
* DIFF - RGB=Albedo
* SPEC - RGB=Color/intensity - A=hardness
* NRM - RGB=BUMP
* AO - RGB=AO; multiplied color onto DIFF

### Transparent Bumped RGBSpec AO (same as above, with spec texture alpha channel controlling specular hardness)
* DIFF - RGB=Albedo, A=Alpha/Opacity
* SPEC - RGB=Color/intensity
* NRM - RGB=BUMP
* AO - RGB=AO; multiplied color onto DIFF

### Bumped Spec AO (KSP compatible except for AO texture)
* DIFF - RGB=Albedo A=specIntensity
* NRM - RGB=BUMP
* AO - RGB=AO; multiplied color onto DIFF