# Resize (Texture/Channel)

Resamples a texture or a single channel to an exact resolution.

![Resize (Texture/Channel) node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOTextureResizeNode.png)

## Inputs

| Input | Type | Description |
|---|---|---|
| **texture** / **channel** | Texture / Channel | Connect exactly one. |
| **Width / Height** | Integer | Target dimensions in pixels. Positive values; both default to 1024. |

## Outputs

| Output | Type | Description |
|---|---|---|
| **texture** / **channel** | Texture / Channel | Resampled pixels of the same kind as the connected input. |

## Properties

| Control | Meaning |
|---|---|
| **Filter** | **Bilinear** (default) interpolates nearby pixels. **Nearest** copies the nearest pixel, useful when mask values must stay discrete. |

## Example workflow

Split Channels → Resize (**Nearest**, matching the target texture's dimensions) → **Factor** on [Mix Textures](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureMixNode).

## Caveats

- Connect only one image input. The node exposes the corresponding output type.
- Large outputs are subject to the texture pipeline's memory limit.

[Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
