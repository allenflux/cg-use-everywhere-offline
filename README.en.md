# Use Everywhere

[简体中文](README.md) · English

## About

Share seeds, prompts and typed inputs across branches without stretching cables across the canvas.

**Features**

- Share seeds and positive or negative prompts across branches
- Filter targets by node title, input or group using regular expressions
- Broadcast up to three inputs at once

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Share a seed across samplers</summary>

1. Choose a shared seed.
2. Add Seed Everywhere.
3. Review the matching inputs.
4. Reuse the seed across samplers.

Nodes · [Seed Everywhere](docs-en/ports-01.md#node-6)

![Share a seed across samplers (Chinese diagram)](docs-cn/art/workflow.svg)

![Seed Everywhere wiring diagram](docs-cn/art/node-006.svg)

</details>

<details>
<summary>String passthrough</summary>

The string `smoke-test` goes directly to the preview node.

Example node · [Simple String](docs-en/ports-01.md#node-7)

![String passthrough](docs-cn/art/node-007.svg)

</details>

## ComfyUI workflow

[String passthrough · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/002-simple-string.json)

The preview should contain `smoke-test`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install cg-use-everywhere-offline@7.8.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Seed Everywhere`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
