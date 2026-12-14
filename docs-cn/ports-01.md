# cg-use-everywhere · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Anything Everywhere](#node-1) | `Anything Everywhere` | 0 / 1 | 无输出端口 |
| [Combo Clone](#node-2) | `Combo Clone` | 1 / 0 | `*` |
| [Anything Everywhere Prompts](#node-3) | `Prompts Everywhere` | 0 / 2 | 无输出端口 |
| [Anything Everywhere Triplet](#node-4) | `Anything Everywhere3` | 0 / 3 | 无输出端口 |
| [Anything Somewhere](#node-5) | `Anything Everywhere?` | 0 / 4 | 无输出端口 |
| [Seed Everywhere](#node-6) | `Seed Everywhere` | 1 / 0 | `INT` |
| [Simple String](#node-7) | `Simple String` | 1 / 0 | `STRING` |

<a name="node-1"></a>

### Anything Everywhere

工作流标识 `Anything Everywhere`　·　菜单 `everywhere`

```mermaid
flowchart LR
    N["Anything Everywhere"]
    B["anything · *"] -->|可选| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `anything` | `*` | 通配类型 |

<a name="node-2"></a>

### Combo Clone

工作流标识 `Combo Clone`　·　菜单 `everywhere`

```mermaid
flowchart LR
    N["Combo Clone"]
    A["combo · COMBO"] -->|必填| N
    N -->|输出| Z["comboout · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `combo` | `COMBO` | 下拉选项 |
| 输出 1 | `comboout` | `*` | 通配类型 |

<a name="node-3"></a>

### Anything Everywhere Prompts

工作流标识 `Prompts Everywhere`　·　菜单 `everywhere/deprecated`

```mermaid
flowchart LR
    N["Anything Everywhere Prompts"]
    B["positive · *<br/>negative · *"] -->|可选| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `positive` | `*` | 通配类型 |
| 可选 | `negative` | `*` | 通配类型 |

<a name="node-4"></a>

### Anything Everywhere Triplet

工作流标识 `Anything Everywhere3`　·　菜单 `everywhere/deprecated`

```mermaid
flowchart LR
    N["Anything Everywhere Triplet"]
    B["anything · *<br/>anything2 · *<br/>anything3 · *"] -->|可选| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `anything` | `*` | 通配类型 |
| 可选 | `anything2` | `*` | 通配类型 |
| 可选 | `anything3` | `*` | 通配类型 |

<a name="node-5"></a>

### Anything Somewhere

工作流标识 `Anything Everywhere?`　·　菜单 `everywhere/deprecated`

```mermaid
flowchart LR
    N["Anything Somewhere"]
    B["anything · *<br/>title_regex · STRING<br/>input_regex · STRING<br/>group_regex · STRING"] -->|可选| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `anything` | `*` | 通配类型 |
| 可选 | `title_regex` | `STRING` | 文本 |
| 可选 | `input_regex` | `STRING` | 文本 |
| 可选 | `group_regex` | `STRING` | 文本 |

<a name="node-6"></a>

### Seed Everywhere

工作流标识 `Seed Everywhere`　·　菜单 `everywhere/deprecated`

```mermaid
flowchart LR
    N["Seed Everywhere"]
    A["seed · INT"] -->|必填| N
    N -->|输出| Z["int · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `int` | `INT` | 整数 |

<a name="node-7"></a>

### Simple String

工作流标识 `Simple String`　·　菜单 `everywhere/deprecated`

```mermaid
flowchart LR
    N["Simple String"]
    A["string · STRING"] -->|必填| N
    N -->|输出| Z["stringout · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `stringout` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
