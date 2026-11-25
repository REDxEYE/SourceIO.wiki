# Export Nodes

SourceIO’s **Source 1 model definition** node tree builds model export recipes from Blender data. In Blender, open a node editor, choose **SourceIO Model Definition**, create a node tree, and add nodes with **Shift+A**. Connect geometry through a **Model entry** to **Source 1 model output**; add optional bodygroups, LODs, collision, materials, flex rules and model settings to the output. Select the output node to set paths and compiler backend.

Nodes are grouped below as in Blender’s Add menu. Each page describes its sockets, properties and a typical use. An unconnected optional input omits that part of the recipe; some inputs accept multiple links.

## Categories

- [Output](#output)
- [Geometry](#geometry)
- [Flex rules](#flex-rules)
- [Model settings](#model-settings)
- [Procedural bones](#procedural-bones)
- [SFM rig](#sfm-rig)
- [Materials](#materials)
- [Textures](#textures)

## Output

Final export settings and compilation target.

- [Source 1 model output](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropModelNode)

## Geometry

Mesh sources, bodygroup choices, collision meshes and LOD replacement.

- [Geometry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropGeometryNode)
- [Model entry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOModelEntryNode)
- [Blank bodygroup choice](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBlankNode)
- [Bodygroup](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBodygroupNode)
- [LOD](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropLodNode)
- [Collision](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropCollisionNode)

## Flex rules

Controllers and expressions for Source facial animation.

- [Flex rule group](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexGroupNode)
- [Flex rules](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRulesNode)
- [Flex controller](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexControllerNode)
- [Virtual controller](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOVirtualControllerNode)
- [Shape flex rule](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexShapeRuleNode)
- [Stereo flex rule](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexStereoRuleNode)
- [Corrective flex rule](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexCorrectiveRuleNode)
- [Flex sequence rule](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexSequenceRuleNode)
- [Flex constant](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexConstantNode)
- [Flex arithmetic](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexMathNode)
- [Flex clamp](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexClampNode)
- [Flex remap](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRemapNode)
- [Flex invert](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexInvertNode)
- [Flex crossfade](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexCrossfadeNode)
- [Flex raw expression](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRawExpressionNode)

## Model settings

Skin families, attachments, hitboxes, idle sequence, QC additions and bone names.

- [Skin family](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropSkinFamilyNode)
- [Attachment](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropAttachmentNode)
- [Hitbox](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropHitboxNode)
- [Idle sequence](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropIdleNode)
- [Raw QC](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropRawQcNode)
- [Bone rename table](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOBoneRenameNode)

## Procedural bones

Engine-driven helper bones.

- [Helper bone](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOHelperBoneNode)

## SFM rig

Control rig definitions for SFM.

- [SFM IK rig](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmIkRigNode)
- [SFM IK chain](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmIkChainNode)
- [SFM FK chain](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmFkChainNode)
- [SFM finger](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmFingerNode)
- [SFM constraint](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmConstraintNode)

## Materials

Source VMT shaders and VTF file output.

- [VMT VertexLitGeneric](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOVertexLitGenericVMTNode)
- [VMT UnlitGeneric](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOUnlitGenericVMTNode)
- [VMT EyeRefract](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOEyeRefractVMTNode)
- [VMT Eyes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOEyesVMTNode)
- [VMT Refract](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIORefractVMTNode)
- [VMT Teeth](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTeethVMTNode)
- [VMT Hair](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOHairVMTNode)
- [VMT Skin](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSkinVMTNode)
- [VMT Generic shader](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOGenericVMTNode)
- [VTF Output](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOVTFOutputNode)

## Textures

Texture inputs, channel operations and preview.

- [Image Source](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOImageSourceNode)
- [External Texture Source](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOExternalTextureNode)
- [Invert Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureInvertChannelsNode)
- [Split Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureSplitChannelsNode)
- [Combine Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureCombineChannelsNode)
- [Mix Textures](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureMixNode)
- [Brightness/Contrast](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureBrightnessContrastNode)
- [Math](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureMathNode)
- [Remap (Channel)](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOChannelRemapNode)
- [Normal Map Ops](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIONormalOpsNode)
- [Height → Normal](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOHeightToNormalNode)
- [Blend Normals](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIONormalBlendNode)
- [Color Space](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOColorSpaceNode)
- [Resize (Texture/Channel)](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureResizeNode)
- [Tile Texture](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureTileNode)
- [PBR to Phong](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPBRToPhongNode)
- [Texture Preview](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTexturePreviewNode)

