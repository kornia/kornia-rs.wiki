# 🚧🚧 Under Construction 🚧🚧

# Introduction
What is [SmolVLM](https://huggingface.co/blog/smolvlm)?

It is a vision-language model (i.e., a specific kind of multi-modal model) that is capable to ground visual information into text, allowing users to upload images and have an LLM agent reason _with_ it. There's an endless possibilities of what VLMs can be used for, but a lot of places has covered it in great details, so why another VLM?

And why Rust?

Lately, Rust has been gaining prominence in robotics where strict memory requirement, safety guarantee, and fast performance are required. We see that SmolVLM, with it's low VRAM requirement (in practice, needs at most about 6GB), it can be utilized on embedded devices easily (e.g., Jetson Nano) to bring VLMs into a more physical/immersive way with humans.

# Demos

## Basic Example [[Code]](https://github.com/kornia/kornia-rs/tree/main/examples/smol_vlm)

## Live Video Feed Example [[HD Video]](https://youtu.be/wvOMlx_NvdQ) [[Code]](https://github.com/kornia/kornia-rs/tree/main/examples/smol_vlm_convo)
![demo_video_feed](https://github.com/user-attachments/assets/384ae9d2-a78b-4748-a2b5-ef05ef006621)

## Conversational Example [[HD Video]](https://youtu.be/1OrXQaCoXMI) [[Code]](https://github.com/kornia/kornia-rs/tree/main/examples/smol_vlm_video)
![demo_convo](https://github.com/user-attachments/assets/b60b0328-13a7-4b46-b499-3d1aa1dcb1a9)

# Evaluations

Some results show the original implementation (Python) still performs better, and in some cases, our implementation were better by a bit or by a lot (OCRBench). This really shows the difficulty in keeping activations consistent across numerical backends. The interesting part with the OCRBench tells us that SmolVLM, the original implementation, still has the potential to be trained on more data to find more optimal weights, or a low-level reshuffling of operations might even yield better results. Regardless, to further stabilize the results for sake of consistency with the original implementation has a diminishing return at this point, which we will relegate to our future work.

Select comparisons:
<img width="1123.109243697479" height="600" alt="all" src="https://github.com/user-attachments/assets/b0032978-7c04-444c-bf56-44584b5d07c8" />

# Validation Insights

We ran some layer validations to check within the layers where the errors are coming from. We also tried other backends but `candle` is the only package that is able to run `smolvlm`. We did try testing with `f32` but the same activation divergence were still present.

## Candle (the only choice)


### 1. Decoder activations and output logits divergence

The biggest insight from this is that deeper the layer the activation go, the more the error accrues, but sort of resets since final operation to (deterministically) get the token with the highest logit rarely changes. So, it would be a bit random (?) since at some generation time, the activation could diverge a lot, producing a largest logit at a different token. This would have a domino effect on later generation, which at that point will always show an high error since the given prompt (cycled back from response of previous iterations) are different.

Additionally, we noticed the layer norms (RMS norm) actually *reduced* the error, reinforcing the idea that normalization consistently offers numerical stability on different numerical backends like here (e.g., cudarc vs PyTorch). All other layers, especially the MLP layers, increases numerical errors more than what the layer norms can reduce, which, unfortunately, results in a slow rise in error over depth.

An image of error between each sub-layers (grouped into macro layers) and over tokens. Each macro layer's output activation error is subdivided in the following order:
1. input RMS Norm
2. self-attention
3. post RMS norm
4. MLP gate
5. MLP activation function
6. MLP down projection
7. MLP up projection
8. the overall final sub-layer of that macro layer.

<img width="1000" height="668.2432432432432" alt="decoder_generation_layer_error_history" src="https://github.com/user-attachments/assets/509cb4cf-7119-4f81-9b1d-1281d7139986" />

### 2. Linear layers

Because of this, we wanted to focus on making sure the outputs are consistent for specific layers such as `Linear` and `LayerNorm` between PyTorch and [candle](https://github.com/huggingface/candle). Unfortunately, the error is still present in small traces which can quickly balloon over depth. There is more research to be done on whether this is the primary cause of logits divergence since the error is quite small compared to what we discussed about on the previous section. Additionally, we couldn't improve this MSE because we were not able to find the C source of the linear layer from PyTorch. This is so we can make sure the order of operations are same and any extra/missing library calls are accounted for.

```
  ❌ test_0: MSE=0.0000000004096404, MAE=0.00001550 (dims: 2048x256, dtype: F32, device: Cpu)
  ❌ test_1: MSE=0.0000000003628351, MAE=0.00001453 (dims: 2048x256, dtype: F32, device: Cpu)
  ...
  ❌ test_48: MSE=0.0000000000824194, MAE=0.00000633 (dims: 512x1024, dtype: F32, device: Cpu)
  ❌ test_49: MSE=0.0000000003840639, MAE=0.00001534 (dims: 2048x256, dtype: F32, device: Cpu)
```
All tests failed. We expected MSE to be 0.0, which is ambitious in hindsight, but it makes sense if we use the CUDA the exactly the same way as PyTorch.

### 3. Vision activations divergence

We have so far only checked against the decoder layers, but what about the vision encoder layers? We un-batched the activations and from its sequential order, we reconstructed its activation as an image to report the errors in a more intuitive, spatial way. Given a few snapshots between the encoder layers, we can actually see that the regions of images with more interesting features (e.g., texts, plastic bags, borders) slowly increased in error, but boring features like the solid color of the whiteboard actually increased more in error over depth. It is almost as if the encoder is able to output *a more stable activation over interesting cues but more unstable activations over a lack of interesting cues.*

What has been consistent across the depth is the stable activations over a small patches in a grid-like fashion. Recall that these are reconstructed activations, so, in reality, all these patches likely come from the same regions across batches (unconfirmed). We are not sure why this is the case and it could be the visual transformer's version of attention sink, which is talked more in the language models [here](https://arxiv.org/pdf/2504.02732). 

<img width="1000" height="516.7464114832536" alt="b" src="https://github.com/user-attachments/assets/282f4c96-2532-43ad-a186-9e77123648ff" />

Reference image:

<img width="400" height="225" alt="IMG_8750" src="https://github.com/user-attachments/assets/04907f74-a65a-43ab-8328-ffcc0bb9214a" />

### 4. Image resize filtering error

This was an implementation oversight, where just swapping the interpolation to the lanczos (used by the original smolvlm) actually got us closer to our baseline result by 87.5% based on CCBench. But even when using the same exact resize filters, some error were still present which we believe where most of the remaining error remains. We even checked Rust's fast_image_resize crate code and Python's PIL implementation of lanczos and there doesn't seem to much difference, other than different numerical backend of course.

#### Bilinear interpolation (MSE Pixel-wise loss)

<img width="800" height="655.9215136650315" alt="bilinear_filter" src="https://github.com/user-attachments/assets/8b287b46-bc08-4f36-ba25-e589e74fe249" />

#### Lanczos interpolation (MSE Pixel-wise loss)

<img width="760" height="659.9154929577464" alt="lanczos_filter" src="https://github.com/user-attachments/assets/339ed516-0581-44cd-9581-623dd07a4248" />

#### Reference image:

<img width="400" height="400" alt="source2" src="https://github.com/user-attachments/assets/7543fc52-b23f-4986-9407-27505bd8da5f" />


## Ort

Ort is the ONNX runtime for Rust. However, there were some missing implementation of some operations, preventing `smolvlm` from running.

## Candle-onnx

This package looks promising at first, but it still relies the same underlying `candle` package, so even if it did work, we would still run into the same diverging activation from various issues like the order of arithmetic operations. Unfortunately, it ran into the same problem with some layers not supported.

# Conclusion + Future work

In the near future, we would like to implement SmolVLM2 along with video understanding functionalities and perhaps better integration with inference-time improvements such as flash attention and quantization. Additionally, testing this on Jetson to see how it fairs in robotics. Three-way testing on individual layers to better understand where the numerical precision errors are coming from and whether it is just Rust's numerical backend.

Link to my merged [PRs](https://github.com/kornia/kornia-rs/pulls?q=is%3Apr+author%3Aandrew-shc).

PR network history:

<img width="500" height="677.925" alt="screenshot_20250928-130244" src="https://github.com/user-attachments/assets/f95e5df7-389b-4007-a8ae-47118dc516fe" />

