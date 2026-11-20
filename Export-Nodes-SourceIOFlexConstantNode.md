# Flex constant

**Category:** Flex rules · **Node ID:** `SourceIOFlexConstantNode`

![Flex constant node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOFlexConstantNode.png)

Outputs a fixed number as a flex expression value. Use it as an operand of [Flex arithmetic](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexMathNode) (offsets, scales) or as a rule's constant weight.

## Inputs

None.

## Outputs

| Socket | Type | Description |
| --- | --- | --- |
| **Value** | Flex expression | The number as text, e.g. `0.5` or `-1.0`. |

## Properties

| Control | Meaning |
| --- | --- |
| **Value** | The constant (default 0.0). Written as a Python-style float with at least one decimal (`2.0`). |

## Example workflow

Link **Value** (0.5) into **B** of a [Flex arithmetic](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexMathNode) set to *Multiply*, and a controller into **A**: the result `(smile * 0.5)` drives half strength.

## Caveats

* There is no unlinked default on input sockets, so a fixed number always needs a Flex constant (or a [Flex raw expression](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRawExpressionNode)) node.
* Only plain numbers are produced; a constant rule weight means the shape never changes at runtime.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
