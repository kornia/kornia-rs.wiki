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

Benchmarks, improvements still need to be made

Select comparisons:
<img width="1123.109243697479" height="600" alt="all" src="https://github.com/user-attachments/assets/b0032978-7c04-444c-bf56-44584b5d07c8" />

# Validation Insights

We ran some layer validations to check within the layers where the errors are coming from. We also tried other backends but `candle` is the only package that is able to run `smolvlm`. We did try testing with `f32` but the same activation divergence were still present.

## Candle (the only choice)


### 1. Language activations + Logits divergence

<img width="1000" height="668.2432432432432" alt="decoder_generation_layer_error_history" src="https://github.com/user-attachments/assets/509cb4cf-7119-4f81-9b1d-1281d7139986" />

### 2. Validating the `Linear` layers and the `LayerNorm` layers between PyTorch and [candle](https://github.com/huggingface/candle) showed there are some unavoidable errors in the produced activations.

```
  ❌ test_0: MSE=0.0000000004096404, MAE=0.00001550 (dims: 2048x256, dtype: F32, device: Cpu)
  ❌ test_1: MSE=0.0000000003628351, MAE=0.00001453 (dims: 2048x256, dtype: F32, device: Cpu)
  ...
  ❌ test_48: MSE=0.0000000000824194, MAE=0.00000633 (dims: 512x1024, dtype: F32, device: Cpu)
  ❌ test_49: MSE=0.0000000003840639, MAE=0.00001534 (dims: 2048x256, dtype: F32, device: Cpu)
```

### 3. Vision activations divergence
<img width="1000" height="516.7464114832536" alt="b" src="https://github.com/user-attachments/assets/282f4c96-2532-43ad-a186-9e77123648ff" />
)

<img width="400" height="225" alt="IMG_8750" src="https://github.com/user-attachments/assets/04907f74-a65a-43ab-8328-ffcc0bb9214a" />

### 4. Image resize filtering error (huge impact)

<img width="400" height="400" alt="source2" src="https://github.com/user-attachments/assets/7543fc52-b23f-4986-9407-27505bd8da5f" />

<img width="800" height="655.9215136650315" alt="bilinear_filter" src="https://github.com/user-attachments/assets/8b287b46-bc08-4f36-ba25-e589e74fe249" />
<img width="760" height="659.9154929577464" alt="lanczos_filter" src="https://github.com/user-attachments/assets/339ed516-0581-44cd-9581-623dd07a4248" />


## Ort

Ort is Rust's ONNX runtime. However, there were some missing implementation of some operations, preventing `smolvlm` from running.

## Candle-onnx

This package looks promising at first, but it still relies the same underlying `candle` package, so even if it did work, we would still run into the same diverging activation from various issues like the order of arithmetic operations. Unfortunately, it ran into the same problem with some layers not supported.

# Conclusion + Future work

Links to PRs


future work (SmolVLM2, flash_attention, better implementations, quantization, more testing on Jetson, three-way testing
