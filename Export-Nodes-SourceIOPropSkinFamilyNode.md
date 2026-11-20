# Skin family

Defines one alternative skin of the model: a list of replacement material names that stand in for the model's materials. Each Skin family node becomes one `{ ... }` row of the `$texturegroup "skinfamilies"` block.

![Skin family node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOPropSkinFamilyNode.png)

*Category: Model settings. Node ID: `SourceIOPropSkinFamilyNode`.*

## Inputs

| Socket | Type | Multi | Meaning |
|---|---|---|---|
| Materials | Material socket | **yes** | VMT material nodes of this skin, in the order of the links (top to bottom as drawn). The VMT file name without extension is used. When something is linked here, the typed names below are ignored. |

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Skin family | Skin group socket | Link to **Skin families** on the [Source 1 model output](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropModelNode). |

## Properties

| Property | Shown | Meaning |
|---|---|---|
| Replacement names text | always | Optional Text block with one bare VMT name per line. |
| Names | while no Text block is set | Inline version of the same list. |

Names are used only when no material is linked. Each line must be a bare VMT name: no `/` or `\`, no `.vmt` extension, not empty.

Resulting QC for two skins with two materials each:

```
$texturegroup "skinfamilies" {
    { "crate_a" "lid_a" }
    { "crate_b" "lid_b" }
}
```

## Example workflow

1. Create the VMT nodes for the base skin and for each variant.
2. Add a Skin family node per row and link the VMT nodes of that row to **Materials**, in the same slot order in every row.
3. Link the Skin family nodes to the output's **Skin families** socket in the order the rows should appear.
4. Also link every VMT node to the model output (Materials) so that they are exported and bound to the mesh slots.

## Caveats

- All Skin family rows must contain the same number of materials ("Skin families must have equal material counts").
- Every name must match the file name (stem) of a VMT that is linked upstream of the model output, whether you used linked materials or typed names; otherwise the export fails with "Skin material … has no linked VMT recipe". Typed names therefore still need a VMT node for that file.
- Names are matched case-insensitively against the linked VMT file names.
- Rows are written in link order.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes).
