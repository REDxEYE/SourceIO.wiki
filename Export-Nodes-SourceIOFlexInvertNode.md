# Flex invert

**Category:** Flex rules · **Node ID:** `SourceIOFlexInvertNode`

![Flex invert node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOFlexInvertNode.png)

Outputs `1 - Value`: a weight that is full when the input is zero and zero when the input is full. Handy for "everything except" masks such as `1 - blink`.

## Inputs

| Socket | Type | Multi-input | Description |
| --- | --- | --- | --- |
| **Value** | Flex expression | No (one link, required) | The value to invert. |

## Outputs

| Socket | Type | Description |
| --- | --- | --- |
| **Value** | Flex expression | `(1.0 - <value>)`. |

## Properties

None; the node only shows the label "1 - Value".

## Example workflow

Controller `blink` → Flex invert → **B** of a [Flex arithmetic](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexMathNode) (*Multiply*) with controller `smile` in **A**: the smile fades out while the eyes blink.

## Caveats

* The formula assumes a 0..1 value; a controller with another range (or a value above 1) gives results below 0 or above 1 – add a [Flex clamp](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexClampNode) if needed.
* The input is required.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
