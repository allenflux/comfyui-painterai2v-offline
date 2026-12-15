# PainterAI2V

简体中文 · [English](README.en.md)

## 简介

将音频编码结果加入图生视频或视频再生成流程。

**主要功能**

- 提供图生视频与视频再生成两种音频引导入口
- 用 `audio_scale` 控制声音对动作的影响
- 可指定首尾帧或沿用上一段的画面

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>用音频引导视频动作</summary>

相关节点　[PainterAI2V](#node-1)

![用音频引导视频动作](docs-cn/art/workflow.svg)

![PainterAI2V 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [PainterAI2V](#node-1)。

将首帧和音频特征接入图生视频流程，分别连接高噪声和低噪声模型。调整音频引导强度后，比较画面动作与声音节奏的对应关系。

[用语音驱动单人说话视频 · JSON](painter%20audio%2Bfirstlastframe%20image%20to%20video-infinitetalk.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-painterai2v-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `PainterAI2V`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>PainterAI2V</summary>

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

</details>

<a name="node-2"></a>

<details>
<summary>PainterAV2V</summary>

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

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
