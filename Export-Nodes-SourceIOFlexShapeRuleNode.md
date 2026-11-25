# Shape flex rule

**Category:** Flex rules · **Node ID:** `SourceIOFlexShapeRuleNode`

![Shape flex rule node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOFlexShapeRuleNode.png)

Drives one shape key of one mesh object from a flex expression. The shape key's weight is the value of the expression at runtime, so linking a controller's *Value* directly gives a plain slider-to-shape mapping, while linking expression nodes builds richer behaviour.

## Inputs

| Socket | Type | Multi-input | Description |
| --- | --- | --- | --- |
| **Value** | Flex expression | No (exactly one link, required) | A controller's **Value**, a constant, or the output of an expression node ([Flex arithmetic](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexMathNode), [Flex clamp](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexClampNode), [Flex remap](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRemapNode), [Flex invert](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexInvertNode), [Flex crossfade](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexCrossfadeNode), [Flex raw expression](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRawExpressionNode), [Flex constant](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexConstantNode)). An unlinked input is an error. |
| **Extra range** | Flex expression | No (optional) | With **Use shape key range** on, controls how much of the extra deformation is applied. Unlinked uses the full range. |

## Outputs

| Socket | Type | Description |
| --- | --- | --- |
| **Rule** | Flex rule | Link to the [Flex rules](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRulesNode) collector's **Rules** input. |

## Properties

| Control | Meaning |
| --- | --- |
| **Mesh object** | The mesh object that owns the shape key. Must be a mesh; the exported rule refers to it by object name. |
| **Shape key** | The shape key to drive (searchable list when the mesh has shape keys). |
| **Wrinkle scale** | Wrinkle-map scale written for this shape key (0 = none). The same shape key must not get conflicting scales. |
| **Use shape key range** | Gives the controller that is connected **directly** to *Value* the shape key's slider min/max (e.g. −1..1 so the key also applies reversed). A line "Controller range a .. b" shows the result. Needs an existing shape key and a controller wired straight to *Value* (not an expression), otherwise export fails. A range outside 0..1 is converted at export: the key is exported scaled by the maximum and, for a negative minimum, an extra generated `<shape>.neg` key is created (the engine ignores weights below 0 and caps them at 1). Ranges equal to 0..1 change nothing. |
| *Status line* | "Orphaned: retained for editing" (the shape key was deleted; the rule is detached from the collector) or "Ambiguous change: retarget and sync" (a deleted and a new key could not be paired). Retarget the **Shape key** and press *Sync shape keys* on the collector. |

**Extra range** is clamped to 0–1. At `0`, a forward pose with a slider maximum above 1 peaks at 1, and the reversed pose is suppressed. At `1`, both reach their full slider limits; values in between interpolate. For a slider range of −2 to 3, a factor of `0.5` gives peaks of −1 and 2. The factor changes deformation strength, not the primary slider's range.

## Example workflow

1. Add a [Flex controller](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexControllerNode) `jaw_open`.
2. Add this node, pick **Mesh object** and **Shape key** `jaw_open`.
3. Link controller **Value** → **Value**; controller **Controller** → collector **Controllers**; **Rule** → collector **Rules**.

## Caveats

* Two rules may not drive the same object + shape key.
* Every shape key of the exported mesh must be covered; any shape without a rule gets an automatic controller named after it.
* If the expression uses a stereo controller, the rule is split at export into generated `shape.L`/`shape.R` halves cut by the mesh's stereo balance. For explicitly authored `.L`/`.R` keys use a [Stereo flex rule](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexStereoRuleNode).
* The Blender driver preview drives the key from the same expression (see the collector page for its limits).

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
