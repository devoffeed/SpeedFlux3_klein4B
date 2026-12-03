# 🎨 FLUX.2 [klein] 4B — Clean Local Wrapper

A lightweight, intuitive local web interface for fast image generation powered by Black Forest Labs' **FLUX.2 [klein] 4B** model. Written 100% in **Python**.

Designed with a focus on minimalism, high inference speed, and low VRAM consumption, allowing you to run smooth generations even on mid-range GPUs.

# <img src="./pythonlogo.png" width="32" height="32" valign="middle" alt="Python Logo"> FLUX.2 [klein] 4B — Clean Local Wrapper
![PyTorch](https://shields.io)
![License](https://shields.io)

---

## ✨ Features

* 🐍 **100% Python:** No complex frontend builds (zero Node.js/npm required) — both backend and UI run seamlessly in a single Python environment. GO is for internet use only, but it can also be used without it.
* ⚡ **Instant Setup:** Minimal configuration out of the box — clone, install, and start generating.
* 🧠 **VRAM Optimization:** Supports quantization (FP8 / GGUF / NF4) and smart CPU offloading to run on GPUs starting from 6–8 GB VRAM.
* 🎛️ **Clean UI:** User-friendly web interface (built with Gradio) featuring keyboard shortcuts, generation history, and aspect ratio presets.
* 🖼️ **Essential Tools:** 
  * `Text-to-Image` generation
  * `Image-to-Image` stylization and variations
