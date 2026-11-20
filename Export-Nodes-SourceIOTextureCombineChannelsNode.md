# Combine Channels

Builds an RGBA texture from four single-channel inputs, for example to pack several masks into one VTF.

![Combine Channels node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOTextureCombineChannelsNode.png)

## Inputs

| Input | Type | Description |
|---|---|---|
| **R** | Channel | Red channel. Unlinked: the socket's own default value (0.0) is used for the whole image. |
| **G** | Channel | Green channel. Unlinked default 0.0. |
| **B** | Channel | Blue channel. Unlinked default 0.0. |
| **A** | Channel | Alpha channel. Unlinked default **1.0** (opaque). |

Each input takes a single link. An unlinked input shows an editable number on the socket; that number fills the entire image for that channel.

## Outputs

| Output | Type | Description |
|---|---|---|
| **texture** | Texture | RGBA float texture (always four channels). |

## Properties

None (the per-socket default values are edited directly on the unlinked sockets).

## How it works

The node needs at least one linked channel, which defines the image size; all linked channels must have the same width and height or the node produces nothing (*output unavailable*). Channels are copied into R, G, B and A without clamping or conversion.

Texture operators are evaluated while the export graph is resolved (and by the [Texture Preview](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTexturePreviewNode) node): upstream image sources are decoded to float arrays, the operator runs on whole images, and the result is passed on without being written anywhere. If an operator cannot produce a result (a required input is unlinked, sizes differ, wrong data type) the export stops with *"<node>: output <name> is unavailable"*.

## Example workflow

- **Phong mask packing:** Split Channels / [Remap (Channel)](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOChannelRemapNode) -> Combine Channels (R = exponent, G = albedo-tint mask, A = rim mask) -> [VTF Output](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOVTFOutputNode) (an alpha-capable format) -> VMT **Phong exponent texture**.
- **Normal map with specular alpha:** [Normal Map Ops](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIONormalOpsNode) -> [Split Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureSplitChannelsNode) (R, G, B) plus a mask channel into **A** -> Combine Channels -> VTF Output.
- **Grayscale to texture:** link the same channel into R, G and B.

## Caveats

- Unconnected R, G, B give 0 (black), not the previous image content.
- If only constants are used (nothing linked) the node has no size and fails.
- Alpha is stored in the output even if you never link **A** (value 1.0); choose a VTF format accordingly.

[Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
