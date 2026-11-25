# Tile Texture

Bakes repeated copies of a texture into the output pixels, without changing material UVs.

![Tile Texture node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOTextureTileNode.png)

## Inputs

| Input | Type | Description |
|---|---|---|
| **texture** | Texture | The source image. Required. |

## Outputs

| Output | Type | Description |
|---|---|---|
| **texture** | Texture | Repeated pixels, including alpha if present. |

## Properties

| Control | Meaning |
|---|---|
| **Tiles X / Tiles Y** | Positive integer counts for horizontal and vertical repeats. Defaults to 1 × 1. |
| **Resize Output** | Off: multiply the input dimensions by the tile counts. On: bilinearly resample the repeated image to the exact output dimensions. |
| **Width / Height** | Output dimensions in pixels. Shown when **Resize Output** is on. |

## Example workflow

Image Source → Tile Texture (**Tiles X** = 2, **Tiles Y** = 3) → VTF Output. A 256 × 256 image becomes 512 × 768 by default; enable **Resize Output** to choose different dimensions without changing the repeat counts.

## Caveats

- This node changes the exported image, not the mesh UVs or material texture transform.
- Large outputs are subject to the texture pipeline's memory limit.

[Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
