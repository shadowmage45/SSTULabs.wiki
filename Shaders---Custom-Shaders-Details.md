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


## KSP Shader Properties and Uses in stock code

### KSP/ScreenSpaceMask
_MinX - screen-space UV mask 0,0 -> 1,1  
_MaxX - screen-space UV mask 0,0 -> 1,1  
_MinY - screen-space UV mask 0,0 -> 1,1  
_MaxY - screen-space UV mask 0,0 -> 1,1  
_Multiplier - unknown, seems to be statically set to '2'  

#### Standard Shaders (diff/spec/bump/emit)
_MainTex - Main Texture.  RGB or RGB-SpecA  
_BumpMap - Normal map texture.  
_RimColor - Part Mouse-over Highlighting (editor/flight).  Blackbody radiation glow.  
_RimFalloff - Part Mouse-over Highlighting? seems to be statically set to '2'  
_Opacity - Part Mouse-over Highlighting.  Controls if a part should be transparent while in the editor while unattached to a craft.  Also used for stock fairings and 'see through' parts/modules (service bays).  
_TemperatureColor - ??? Used, but unknown wtf it does.  How is it different than blackbody glow?  Is it used by the 'part temperature overlay'?  
_EmissiveColor - Only used in IVA props for glowing button updating (status lights).  
_Color - Only used in IVA props and 'GalaxyCubeControl' whatever that is...  
_TintColor - Unused  
upMatrix  
localMatrix  
_subdiv  
_LayerTransparentFX - Unused  