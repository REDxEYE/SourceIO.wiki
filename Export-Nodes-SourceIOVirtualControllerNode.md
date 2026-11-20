# Virtual controller

**Category:** Flex rules · **Node ID:** `SourceIOVirtualControllerNode`

![Virtual controller node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOVirtualControllerNode.png)

A flex controller that never drives a shape key directly: it is a slider that exists only to feed expressions (for example a "mood" slider that several rules read). It is otherwise identical to the [Flex controller](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexControllerNode), which automatically becomes direct only when exactly one rule uses it as its whole expression. Use a virtual controller when you want to be explicit that the slider is expression-only.

## Inputs

None.

## Outputs

| Socket | Type | Description |
| --- | --- | --- |
| **Value** | Flex expression | The controller's name as an expression value. Link to rules or to math/clamp/remap/invert/crossfade nodes. |
| **Controller** | Flex controller | Link to the [Flex rules](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRulesNode) collector's **Controllers** input. Required when **Value** is used, otherwise export fails. |

## Properties

| Control | Meaning |
| --- | --- |
| **Controller name** | Name used in expressions and in the exported model. Spaces/symbols become `_`; an "Exports as …" line shows the sanitized name. Required and unique. |
| **Stereo** | Exports the controller as a `right_<name>` / `left_<name>` pair merged into one stereo slider by studiomdl, if rules use it. |
| **Eyelid** | Writes the controller's eyelid flag to the exported model. |
| **Minimum** / **Maximum** | Slider range (defaults 0.0 / 1.0); minimum must be below maximum. |

## Example workflow

1. Add a Virtual controller named `anger`.
2. Link **Value** into two [Flex arithmetic](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexMathNode) nodes (e.g. `anger * brow_down` for different shapes) or into a [Corrective flex rule](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexCorrectiveRuleNode) *Drivers* input.
3. Link **Controller** to the collector's **Controllers** input.

## Caveats

* It has no shape key of its own and no wrinkle scale.
* A rule driven by the bare virtual controller name still evaluates its own expression; it does not turn the controller into a direct one.
* In the Blender driver preview it appears as an ordinary slider like any other controller.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
