# Mix Textures

Blends two textures using a constant factor or a per-pixel mask.

![Mix Textures node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOTextureMixNode.png)

## Inputs

| Input | Type | Description |
|---|---|---|
| **A** | Texture | First texture. Required. |
| **B** | Texture | Second texture. Required, with the same dimensions as A. |
| **Factor** | Channel or constant | `0` selects A, `1` selects B. Unlinked defaults to `0.5`; a linked mask must have the same dimensions as A and B. Values are clamped to 0–1. |

## Outputs

| Output | Type | Description |
|---|---|---|
| **texture** | Texture | `A × (1 − Factor) + B × Factor`. When present, alpha is blended too. RGB is treated as opaque when mixed with RGBA. |

## Example workflow

Connect two Image Sources to **A** and **B**. Run a mask through [Split Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureSplitChannelsNode) and connect the desired channel to **Factor**. Preview the result or send it to VTF Output.

## Caveats

- The node does not resize mismatched inputs. Use [Resize (Texture/Channel)](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureResizeNode) first.
- Use [Blend Normals](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIONormalBlendNode) for normal-map-specific blending.

[Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
