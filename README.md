<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="PainterAI2V · 用音频特征引导图生视频中的动作"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

将音频编码结果加入图生视频或视频再生成流程。可指定首尾帧或沿用上一段画面，用音频引导强度调节动作与声音的关联。

## 使用示例

![准备首帧和音频特征 → 连接高低噪声模型 → 设置音频引导强度 → 将模型和条件送入采样器](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-painterai2v-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **PainterAI2V**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [PainterAI2V](#node-1) | `PainterAI2V` | 14 / 4 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [PainterAV2V](#node-2) | `PainterAV2V` | 12 / 3 | `MODEL` · `CONDITIONING` · `LATENT` |

<a name="node-1"></a>

### PainterAI2V

工作流标识 `PainterAI2V`　·　菜单 `conditioning/video_models`

![PainterAI2V · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMFY_DYNAMICCOMBO_V3` | — |
| 必填 | `model_high_noise` | `MODEL` | 扩散模型 |
| 必填 | `model_low_noise` | `MODEL` | 扩散模型 |
| 必填 | `model_patch` | `MODEL_PATCH` | — |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 16 ～ 16384 |
| 必填 | `height` | `INT` | 16 ～ 16384 |
| 必填 | `length` | `INT` | 1 ～ 16384 |
| 必填 | `video_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `audio_encoder_output_1` | `AUDIO_ENCODER_OUTPUT` | — |
| 必填 | `motion_frame` | `INT` | 1 ～ 33 |
| 必填 | `audio_scale` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 可选 | `previous_frames` | `IMAGE` | 图像批次 |
| 输出 1 | `high_model` | `MODEL` | 扩散模型 |
| 输出 2 | `low_model` | `MODEL` | 扩散模型 |
| 输出 3 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 4 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 5 | `latent` | `LATENT` | 潜空间样本 |
| 输出 6 | `trim_image` | `INT` | 整数 |

<a name="node-2"></a>

### PainterAV2V

工作流标识 `PainterAV2V`　·　菜单 `conditioning/video_models`

![PainterAV2V · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `model_patch` | `MODEL_PATCH` | — |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 16 ～ 16384 |
| 必填 | `height` | `INT` | 16 ～ 16384 |
| 必填 | `length` | `INT` | 1 ～ 16384 |
| 必填 | `fps` | `FLOAT` | 1.0 ～ 60.0 |
| 必填 | `audio_encoder` | `AUDIO_ENCODER_OUTPUT` | — |
| 必填 | `video` | `IMAGE` | 图像批次 |
| 必填 | `audio_scale` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 4 | `latent` | `LATENT` | 潜空间样本 |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-painterai2v-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-PainterAI2V](https://github.com/princepainter/ComfyUI-PainterAI2V.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`18` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
