# Use Everywhere · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### everywhere

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Anything Everywhere](ports-01.md#node-1) | `Anything Everywhere` | 0 / 1 | 无输出端口 |
| [Combo Clone](ports-01.md#node-2) | `Combo Clone` | 1 / 0 | `*` |

<a name="group-2"></a>

### everywhere/deprecated

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Anything Everywhere Prompts](ports-01.md#node-3) | `Prompts Everywhere` | 0 / 2 | 无输出端口 |
| [Anything Everywhere Triplet](ports-01.md#node-4) | `Anything Everywhere3` | 0 / 3 | 无输出端口 |
| [Anything Somewhere](ports-01.md#node-5) | `Anything Everywhere?` | 0 / 4 | 无输出端口 |
| [Seed Everywhere](ports-01.md#node-6) | `Seed Everywhere` | 1 / 0 | `INT` |
| [Simple String](ports-01.md#node-7) | `Simple String` | 1 / 0 | `STRING` |
