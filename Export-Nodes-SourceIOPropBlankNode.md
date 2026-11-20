# Blank bodygroup choice

An explicit "show nothing" choice for a bodygroup. It becomes the `blank` line of a `$bodygroup` block.

![Blank bodygroup choice node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOPropBlankNode.png)

*Category: Geometry. Node ID: `SourceIOPropBlankNode`.*

## Inputs

None.

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Blank | Object socket | Link to **Choices** of a [Bodygroup](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBodygroupNode). |

## Properties

None. The node body only shows the label "Explicit blank choice".

## Example workflow

1. Create two [Geometry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropGeometryNode) nodes, `hat` and `helmet`.
2. Add a Blank node.
3. Link `hat`, `helmet` and the Blank node, in that order, to the **Choices** of a Bodygroup named `headwear`.
4. The QC gets `studio "hat.dmx"`, `studio "helmet.dmx"` and `blank` in that order, so the blank choice is the third selectable value.

## Caveats

- It is only valid as a bodygroup choice. Linked anywhere else that expects geometry, the export fails with "wrong recipe type".
- Choice order is the order of the links on the Bodygroup's multi-input socket. If a model should start with nothing shown, link the Blank node first.
- The Blank node carries no data of its own; a bodygroup still needs at least one choice in total.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes).
