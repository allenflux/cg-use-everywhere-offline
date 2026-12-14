# cg use everywhere

让多条分支共享提示词、种子或其他输入，减少跨画布的长连线。可用 Anything Everywhere 按类型分发数据，需要精确控制接收范围时再设置匹配条件。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/002-simple-string.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["设置共享种子"] --> B["添加种子广播节点"] --> C["检查匹配的输入口"] --> D["多路采样共用种子"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **7.8.4**　·　**7** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install cg-use-everywhere-offline@7.8.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Anything Everywhere**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Anything Everywhere](docs-cn/ports-01.md#node-1) | `Anything Everywhere` | 0 / 1 | 无输出端口 |
| [Combo Clone](docs-cn/ports-01.md#node-2) | `Combo Clone` | 1 / 0 | `*` |
| [Anything Everywhere Prompts](docs-cn/ports-01.md#node-3) | `Prompts Everywhere` | 0 / 2 | 无输出端口 |
| [Anything Everywhere Triplet](docs-cn/ports-01.md#node-4) | `Anything Everywhere3` | 0 / 3 | 无输出端口 |
| [Anything Somewhere](docs-cn/ports-01.md#node-5) | `Anything Everywhere?` | 0 / 4 | 无输出端口 |
| [Seed Everywhere](docs-cn/ports-01.md#node-6) | `Seed Everywhere` | 1 / 0 | `INT` |
| [Simple String](docs-cn/ports-01.md#node-7) | `Simple String` | 1 / 0 | `STRING` |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# cg-use-everywhere-offline

Offline-ready, memory-guarded repackaging of [cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
