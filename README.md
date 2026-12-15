# Use Everywhere

简体中文 · [English](README.en.md)

## 简介

让多条分支共享提示词、种子或其他输入，减少跨画布的长连线。

**主要功能**

- 跨分支共享种子与正负提示词
- 用正则表达式限定节点标题、输入名与分组
- 一次广播最多三路输入

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>让多个采样器共用同一种子</summary>

让多个采样器共用一个种子，方便比较模型或参数带来的差异。连接前先检查匹配范围，避免把其他分支也纳入广播。

相关节点　[Seed Everywhere](docs-cn/ports-01.md#node-6)

![让多个采样器共用同一种子](docs-cn/art/workflow.svg)

![Seed Everywhere 接线图](docs-cn/art/node-006.svg)

</details>

<details>
<summary>文本直传</summary>

把字符串 `smoke-test` 直接传给通用预览节点。

示例节点　[Simple String](docs-cn/ports-01.md#node-7)

![文本直传](docs-cn/art/node-007.svg)

</details>

## ComfyUI 工作流

[文本直传 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/002-simple-string.json)

预览文本应包含 `smoke-test`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install cg-use-everywhere-offline@7.8.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Seed Everywhere`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
