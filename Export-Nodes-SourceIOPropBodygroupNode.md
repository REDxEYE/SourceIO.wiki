# Bodygroup

Groups several mutually exclusive meshes into one `$bodygroup` block, so the model can switch between them in game or in a model viewer.

![Bodygroup node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOPropBodygroupNode.png)

*Category: Geometry. Node ID: `SourceIOPropBodygroupNode`.*

## Inputs

| Socket | Type | Multi | Meaning |
|---|---|---|---|
| Choices | Object socket | **yes** | The selectable choices: [Geometry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropGeometryNode) nodes and/or [Blank bodygroup choice](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBlankNode) nodes. The order of the links (top to bottom as drawn) is the order of the choices. At least one is required. |

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Bodygroup | Bodygroup socket | Link to **Bodygroups** on the [Source 1 model output](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropModelNode). |

## Properties

| Property | Meaning |
|---|---|
| Bodygroup name | Name written in the QC (`$bodygroup "name" { ... }`). Required, single line, and unique among all bodygroup and model entry names. |

Resulting QC:

```
$bodygroup "headwear" {
    studio "hat.dmx"
    studio "helmet.dmx"
    blank
}
```

## Example workflow

1. Create a Geometry node for each variant (`hat`, `helmet`), each with its own basename.
2. Add a Blank node if "nothing" should be selectable.
3. Link the nodes to **Choices**; link **Bodygroup** to the model output's **Bodygroups**.
4. Press *Preview Source 1 export* and check the `$bodygroup` block in the preview Text.

## Caveats

- Choices other than geometry or blank nodes are rejected ("wrong recipe type").
- A geometry that is used in a bodygroup is exported as its own mesh file; if a flex rule set targets its meshes and no `$model` entry uses it, the exporter writes a flex-only entry so that the bodygroup mesh carries the flex data too.
- Bodygroup meshes can be LOD sources; the source of a [LOD](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropLodNode) must belong to a model entry or a bodygroup.
- A bodygroup mesh does not drive vertex animations (they need a `$model` entry).

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes).
