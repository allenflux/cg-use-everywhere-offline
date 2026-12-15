# Use Everywhere · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### everywhere

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Anything Everywhere](ports-01.md#node-1) | `Anything Everywhere` | 0 / 1 | No outputs |
| [Combo Clone](ports-01.md#node-2) | `Combo Clone` | 1 / 0 | `*` |

<a name="group-2"></a>

### everywhere/deprecated

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Anything Everywhere Prompts](ports-01.md#node-3) | `Prompts Everywhere` | 0 / 2 | No outputs |
| [Anything Everywhere Triplet](ports-01.md#node-4) | `Anything Everywhere3` | 0 / 3 | No outputs |
| [Anything Somewhere](ports-01.md#node-5) | `Anything Everywhere?` | 0 / 4 | No outputs |
| [Seed Everywhere](ports-01.md#node-6) | `Seed Everywhere` | 1 / 0 | `INT` |
| [Simple String](ports-01.md#node-7) | `Simple String` | 1 / 0 | `STRING` |
