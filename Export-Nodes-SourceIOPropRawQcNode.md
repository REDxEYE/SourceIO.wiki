# Raw QC

An escape hatch: writes your own QC text into the generated QC for directives that no node covers.

![Raw QC node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOPropRawQcNode.png)

*Category: Model settings. Node ID: `SourceIOPropRawQcNode`.*

## Inputs

None.

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| QC | Raw QC socket | Link to **Raw QC** on the [Source 1 model output](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropModelNode) (multi-input; snippets are written in link order). |

## Properties

| Property | Shown | Meaning |
|---|---|---|
| QC text block | always | A Blender Text block whose full contents are inserted. Takes priority over the inline line. |
| Line | while no Text block is set | One QC line typed inline. |

The snippet is emitted verbatim (trailing newlines trimmed), **after** all typed directives (`$modelname`, `$model`, `$bodygroup`, collision, attachments, hitboxes, `$proceduralbones`, sequences). Nothing is validated or rewritten, so paths and names must already be correct for the generated QC folder layout.

## Example workflow

1. Create a Text block `extra.qc` containing, for example, `$surfaceprop "wood"` and `$illumposition 0 0 12`.
2. Add a Raw QC node, assign the Text block.
3. Link **QC** to the output's **Raw QC** socket.
4. Use *Preview Source 1 export*; the snippet appears at the end of the QC in the preview Text.

## Caveats

- An empty snippet (blank text or only whitespace) or text containing a NUL character is rejected.
- Raw QC is only part of the QC route. **Direct export cannot use it**: each Raw QC node produces an error in *Check direct export* and blocks compilation. Use the Built-in studiomdl backend (or another QC-based backend) or replace the snippet with nodes.
- The text is read when the graph is evaluated, so later edits to the Text block are picked up by the next preview or export.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes).
