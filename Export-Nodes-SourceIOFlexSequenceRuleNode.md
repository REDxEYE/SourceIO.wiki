# Flex sequence rule

**Category:** Flex rules · **Node ID:** `SourceIOFlexSequenceRuleNode`

![Flex sequence rule node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO/images/export-nodes/SourceIOFlexSequenceRuleNode.png)

> [!WARNING]
> The first pose is active by default, at controller value `0`. Choose **Basis** as the first key to start with no deformation, or place it elsewhere for a neutral stop. Basis occupies a stop but does not export a flex.

Drives an ordered list of shape keys on one mesh from a single 0–1 controller. Each pose gets an evenly spaced stop. Between stops, the two adjacent poses crossfade with eased interpolation.

## Inputs

| Socket | Type | Multi-input | Description |
| --- | --- | --- | --- |
| **Value** | Flex controller value | No (required) | Connect **Value** directly from one non-stereo controller with range 0–1. |
| **Extra range** | Flex expression | No (optional) | With **Use shape key range** on, scales only extra deformation, not the positions of the stops. `0` limits forward poses to their ordinary strength and suppresses reversed poses; `1` uses the full selected slider limits. Unlinked uses the full limits. |

## Outputs

| Socket | Type | Description |
| --- | --- | --- |
| **Rule** | Flex rule | Connect to **Rules** on the [Flex rules](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRulesNode) collector. |

## Properties

| Control | Meaning |
| --- | --- |
| **Mesh object** | Mesh that owns all the selected keys. |
| **Shape key list** | Select at least two distinct keys. The mesh's reference key (usually **Basis**) is a neutral stop. Use **Add shape key**, the arrows, and **×** to manage the order. |
| **Use shape key range** | Off by default: each key peaks at weight 1. On: a positive slider maximum sets the forward peak, and a negative minimum inserts a reversed pose before the forward pose. The controller stays at 0–1. |

## Example workflow

1. Choose your mesh and list `Basis`, `Neutral`, and `Wide` in that order.
2. Link a [Virtual controller](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOVirtualControllerNode)'s **Value** to the sequence. Connect its **Controller** and the sequence's **Rule** to the same collector.
3. With **Use shape key range** off, neither flex is active at `0`, `Neutral` peaks at `0.5`, and `Wide` peaks at `1`.

## Caveats

* Don't drive the same keys again with separate rules. A generated `<shape>.neg` name must not collide with an existing key.

Back to [Export Nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes)
