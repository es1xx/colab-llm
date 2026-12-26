# Colab AI Tools (LLM + Photo + Video on T4 / L4 / A100 GPU)

## 1. Локальні LLM (Ollama + Gradio + API Tunnel)
[![Open LLM In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/es1xx/colab-llm/blob/main/colab_llm.ipynb)

Моделі: `qwen2.5:14b`, `qwen2.5-coder:14b`, `gemma3:12b`, `deepseek-r1:14b`, `llama3.1:8b`, `qwen2.5:7b`.

---

## 2. Фото- та Відеогенератор (RealVisXL V5 / DreamShaper XL / SDXL-Turbo + Wan2.1 Video)
[![Open Media In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/es1xx/colab-llm/blob/main/colab_media.ipynb)

- **Фото (1024×1024 за 4–6 сек на T4):** `RealVisXL V5.0 Lightning`, `DreamShaper XL v2 Turbo`, `SDXL-Turbo`
- **Відео (832×480 @ 16fps на T4):** `Wan2.1-T2V-1.3B` (Text-to-Video, MP4)
- Обидва піднімають зручний веб-інтерфейс `https://xxxx.gradio.live` для телефона і ноута, без жодних токенів HuggingFace.
