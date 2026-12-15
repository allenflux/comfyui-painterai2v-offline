# PainterAI2V

[简体中文](README.md) · English

## About

Use encoded audio to guide image-to-video or video-to-video generation. Adjust audio guidance strength before passing the models and conditioning to a sampler.

**Features**

- Guide image-to-video and video-to-video generation with audio
- Control how strongly audio guides motion with `audio_scale`
- Supply start and end frames or reuse frames from the preceding clip

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Guide video motion with audio</summary>

Nodes · [PainterAI2V](#node-1)

![Guide video motion with audio (Chinese diagram)](docs-cn/art/workflow.svg)

![PainterAI2V wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [PainterAI2V](#node-1).

1. Prepare the first frame and audio features.
2. Connect high- and low-noise models.
3. Set audio guidance strength.
4. Pass models and conditioning to the sampler.

[Animate one speaker from a voice recording · JSON](painter%20audio%2Bfirstlastframe%20image%20to%20video-infinitetalk.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-painterai2v-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `PainterAI2V`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>PainterAI2V</summary>

Workflow ID `PainterAI2V` · Menu `conditioning/video_models`

![PainterAI2V · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMFY_DYNAMICCOMBO_V3` | — |
| Required | `model_high_noise` | `MODEL` | Diffusion model |
| Required | `model_low_noise` | `MODEL` | Diffusion model |
| Required | `model_patch` | `MODEL_PATCH` | — |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 16 to 16384 |
| Required | `height` | `INT` | 16 to 16384 |
| Required | `length` | `INT` | 1 to 16384 |
| Required | `video_fps` | `FLOAT` | 1.0 to 120.0 |
| Required | `audio_encoder_output_1` | `AUDIO_ENCODER_OUTPUT` | — |
| Required | `motion_frame` | `INT` | 1 to 33 |
| Required | `audio_scale` | `FLOAT` | -10.0 to 10.0 |
| Optional | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| Optional | `start_image` | `IMAGE` | Image batch |
| Optional | `end_image` | `IMAGE` | Image batch |
| Optional | `previous_frames` | `IMAGE` | Image batch |
| Output 1 | `high_model` | `MODEL` | Diffusion model |
| Output 2 | `low_model` | `MODEL` | Diffusion model |
| Output 3 | `positive` | `CONDITIONING` | Conditioning |
| Output 4 | `negative` | `CONDITIONING` | Conditioning |
| Output 5 | `latent` | `LATENT` | Latent samples |
| Output 6 | `trim_image` | `INT` | Integer |

</details>

<a name="node-2"></a>

<details>
<summary>PainterAV2V</summary>

Workflow ID `PainterAV2V` · Menu `conditioning/video_models`

![PainterAV2V · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `model_patch` | `MODEL_PATCH` | — |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 16 to 16384 |
| Required | `height` | `INT` | 16 to 16384 |
| Required | `length` | `INT` | 1 to 16384 |
| Required | `fps` | `FLOAT` | 1.0 to 60.0 |
| Required | `audio_encoder` | `AUDIO_ENCODER_OUTPUT` | — |
| Required | `video` | `IMAGE` | Image batch |
| Required | `audio_scale` | `FLOAT` | -10.0 to 10.0 |
| Optional | `mask` | `MASK` | Mask |
| Optional | `start_image` | `IMAGE` | Image batch |
| Optional | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |
| Output 4 | `latent` | `LATENT` | Latent samples |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
