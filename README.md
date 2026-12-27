# 🚀 ComfyUI Workflows — PobreIA

Bienvenido al repositorio oficial de workflows de **ComfyUI** del canal **[PobreIA](https://www.youtube.com/@PobreIA)**. 

Flujos de Trabajo para ComfyUI altamente optimizados para GPUs de 4GB, 6GB y 8GB de VRAM, enfocados en:
- Generación y Edición: Flux 2 Klein, Flux 3 Klein, Z-Image Turbo, MOSS, Qwen, FIBO 2, Minimax H3, Ideogram, Ming (GGUF, W4A8 y W6A8).
- Control y Guiado: ControlNet Union 2.1 y LoRAs de reemplazo facial (BFS).
- IA Local y Prompts: Integración con Ollama y Qwen 3.

---

## 📂 Lista de Workflows Disponibles

| Workflow | Descripción | Requisitos VRAM | Tutorial |
| :--- | :--- | :--- | :--- |
| **Ideogram 4.6** | Genera imágenes con calidad excelente (w4a8) | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=4fvvrDnBsHI) |
| **Ideogram 4.6 Edit** | Edita imágenes con calidad excelente (w4a8) | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=4fvvrDnBsHI) |
| **MING Image 0.2** | Genera imágenes desde 2 MP con calidad excelente (w6a8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=4jTb4-J8v2U) |
| **MING Image 0.2 Edit** | Edita imágenes con el mejor modelo actual (w6a8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=4jTb4-J8v2U) |
| **Minimax H3 Image** | Genera imagen hasta en 16 Megapixeles con solo 6 pasos! (W4A8) | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=SZS44oeKoWU) |
| **Minimax H3 Image Edit** | Edita imagen hasta en 16 Megapixeles, workflow super optimizado (W4A8) | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=SZS44oeKoWU) |
| **Minimax H3 8 Steps w6a8** | Genera video ultra rápido, workflow super optimizado (W6A8) | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=IPU7erLA19U) |
| **FIBO 2 Edit Turbo w4a8** | Edita imágenes con calidad increíble en solo 4 pasos (W4A8) | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=sJ6ilKD8SIQ) |
| **MOSS Image 8Steps W4A8** | Genera imágenes geniales, comparativa 8x25x50 pasos (W4A8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=UdcntvQpgAU) |
| **Flux 2 Klein 4B GGUF Headswap** | Head Swap/Rostros usando LoRA Best-Face-Swap | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=OXcE3ABgSzo) |
| **Flux 2 Klein 4B GGUF T2i** | Edición de imagen mediante Text to image (Solo texto) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=n3Tjr18E00w) |
| **Flux 3 Klein w4a8** | Genera súper rápido con FLUX 3, workflow completo (W4A8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=9us7qo6RUs0) |
| **Flux 3 Klein Edit w4a8** | Añade y borra objetos súper rápido con FLUX 3 (W4A8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=9us7qo6RUs0) |
| **Flux 3 Klein Edit bbox w4a8** | Utiliza Bounding Boxes para edición Regional en FLUX 3 (W4A8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=9us7qo6RUs0) |
| **Z Image Turbo GGUF Ollama** | Generar imágenes con prompts optimizadas (Ollama) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=4AaEvtyNDhI) |
| **Z Image Turbo GGUF Controlnet** | Uso de ZiT Controlnet Turbo Fun Union 2.1 (Canny/OpenPose) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=ULvhNbhS6TY) |
| **KROMA Turbo Image W4A8** | Generar imágenes geniales con solo 4 pasos! Krea 2 + Chroma | 6GB | [📖 Video YT](https://www.youtube.com/watch?v=eHr_m7hdaE8) |
| **QWEN Image 2.1 W4A8** | Generación de imágenes con modelo Turbo y Base (W4A8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=qGacKaCYUzU) |
| **QWEN Image 2.1 Edit W4A8** | Edición de imágenes, quitar backgrounds con modelo Turbo (W4A8) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=qGacKaCYUzU) |
| **Qwen3 TTS 1.7B Optimizado** | Genera y Clona voces fácil mediante Text To Speech (Qwen3TTS) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=8_4-QSTGfqc) |
| **SeedVR2 Upscale GGUF** | Mejora la calidad de tus imágenes, workflow optimizado (SeedVR2) | 4GB | [📖 Video YT](https://www.youtube.com/watch?v=OTxpb5IJe_w) |

---

## 🤖 Modelos y Recursos Utilizados

A continuación encuentra los enlaces de descarga directa para los modelos y herramientas de los workflows:

### 🧠 Modelos Principales & Diffusion
* **Flux 2 Klein 4B (GGUF):** [HuggingFace - unsloth/FLUX.2-klein-4B-GGUF](https://huggingface.co/unsloth/FLUX.2-klein-4B-GGUF)
* **Flux 2/3 Klein (W4A8):** [HuggingFace - realrebelai/Rebels_w4a8s - Flux](https://huggingface.co/realrebelai/Rebels_w4a8s/tree/main/FLUX)
* **Flux 3 Klein (GGUF):** [HuggingFace - unsloth/flux-3-image-klein-GGUF](https://huggingface.co/unsloth/flux-3-image-klein-GGUF)
* **Z-Image Turbo (GGUF):** [HuggingFace - jayn7/Z-Image-Turbo-GGUF](https://huggingface.co/jayn7/Z-Image-Turbo-GGUF)
* **Z-Image Turbo (W4A8):** [HuggingFace - realrebelai/Rebels_w4a8s - ZiT](https://huggingface.co/realrebelai/Rebels_w4a8s/tree/main/Z-Image)
* **MOSS Image (GGUF/W4A8):** [HuggingFace - realrebelai/MOSS-Image_GGUFs](https://huggingface.co/realrebelai/MOSS-Image_GGUFs)
* **KROMA Turbo (W4A8):** [HuggingFace - Clybius/Kroma-Quantizations](https://huggingface.co/Clybius/Kroma-Quantizations/tree/main)
* **KROMA Turbo (GGUF):** [HuggingFace - Abiray/Kroma-v0.3.1-Turbo-OPD-GGUF](https://huggingface.co/Abiray/Kroma-v0.3.1-Turbo-OPD-GGUF/tree/main)
* **Qwen Image 2.1 (W4A8):** [Qwen Image 2.1/Turbo - Civitai](https://civitai.com/models/2951557/qwen-image-21turbo-int4w4a8int6w6a8int8)
* **Qwen Image 2.1 (GGUF):** [HuggingFace - unsloth/Qwen-Image-2.1-Turbo-GGUF](https://huggingface.co/unsloth/Qwen-Image-2.1-Turbo-GGUF)
* **FIBO 2 Edit Turbo (GGUF/W4A8):** [HuggingFace - realrebelai/Fibo-2.0_GGUFs](https://huggingface.co/realrebelai/Fibo-2.0_GGUFs/tree/main)
* **MINIMAX H3 PRISM_DMAD_PDMD (W6A8):** [HuggingFace - OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM)
* **MINIMAX H3 TriPRISM TurboFusion (W6A8):** [HuggingFace - OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion/tree/main)
* **MINIMAX H3 Image (W4A8):** [HuggingFace - Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/tree/main/diffusion_models)
* **MING Image 0.2 Design (GGUF/W4A8/W6A8):** [HuggingFace - realrebelai/Ming-Image-Design-0.2_GGUFs](https://huggingface.co/realrebelai/Ming-Image-Design-0.2_GGUFs/tree/main)
* **Ideogram 4.6 Dev (GGUF/W4A8/W6A8):** [HuggingFace - realrebelai/Ideogram-4.6-Dev_GGUFs](https://huggingface.co/realrebelai/Ideogram-4.6-Dev_GGUFs/tree/main) 

### 📝 Text Encoders & LLMs
* **Qwen 3 4B (GGUF):** [HuggingFace - Qwen/Qwen3-4B-GGUF](https://huggingface.co/Qwen/Qwen3-4B-GGUF)
* **Qwen 3 VL 4B (W4A8):** [HuggingFace - JoaoZaokk/Qwen3-VL-4B-W4A8](https://huggingface.co/JoaoZaokk/Qwen3-VL-4B-W4A8-ConvRot/tree/main)
* **Qwen 3.5 9B (W4A8):** [HuggingFace - Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image/tree/main/text_encoders)
* **Qwen 3.5 9B Upsampler (W4A8):** [HuggingFace - black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/tree/main/text_encoders)
* **Qwen 3.5 8B (W4A8):** [HuggingFace - Comfy-Org/Qwen-Image-2.1/text_encoders](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/tree/main/text_encoders)
* **Ollama (Prompts locales):** [Ollama Official Download](https://ollama.com/download/windows)
* **Qwen 3 VL 32B Minimax H3 (NVFP4):** [HuggingFace - Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/text_encoders/)
* **Qwen 3 VL 32B Minimax H3 (W4A8):** [HuggingFace - Winnougan/MiniMax-H3-INT4_Convrot_ComfyUI](https://huggingface.co/Winnougan/MiniMax-H3-INT4_Convrot_ComfyUI/tree/main)
* **MING Image Ling 2.0 (W4A8):** [HuggingFace - Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image/tree/main/text_encoders)

### 🎨 VAE, LoRA & ControlNet
* **VAE Flux (ae.safetensors):** [HuggingFace - Comfy-Org/flux2-dev](https://huggingface.co/Comfy-Org/flux2-dev)
* **LoRA Best Face Swap (BFS):** [HuggingFace - Alissonerdx/BFS-Best-Face-Swap](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap)
* **ControlNet Z-Image-Turbo Fun Union 2.1:** [HuggingFace - alibaba-pai/Z-Image-Turbo-Fun-Controlnet-Union-2.1](https://huggingface.co/alibaba-pai/Z-Image-Turbo-Fun-Controlnet-Union-2.1)
* **Texture Fix VAE for Qwen Image 2.1:** [HuggingFace - madebyollin/texture-fix-vae-for-qwen-image-2.1 ](https://huggingface.co/madebyollin/texture-fix-vae-for-qwen-image-2.1/tree/main)
* **Wan 2.1:** [HuggingFace - Comfy-Org/Wan-2.1](https://huggingface.co/Comfy-Org/Wan-2.1/tree/main/split_files/vae)
* **Minimax H3 Audio/Video:** [HuggingFace - Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae)
* **MING Image:** [HuggingFace - Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image/tree/main/vae)
* **Ideogram 4.6 3 Steps LoRA:** [HuggingFace - lvladikov/Ideogram-4.6-dev-Distill-3steps-eDMD-LADD-LoRA](https://huggingface.co/lvladikov/Ideogram-4.6-dev-Distill-3steps-eDMD-LADD-LoRA/tree/main)

### 🚀 Upscale, Audio & LipSync
* **SeedVR2 (Super Resolución / Upscale GGUF):** [HuggingFace - cmeka/SeedVR2-GGUF](https://huggingface.co/cmeka/SeedVR2-GGUF)
* **NVIDIA RTX Video Super Resolution (Upscale Nativo):** [NVIDIA Broadcast Download Resources | NVIDIA](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-sdk/resources/)
* **Qwen3 TTS 1.7B (Voz y Clonación):** [HuggingFace Collection - Qwen/qwen3-tts](https://huggingface.co/collections/Qwen/qwen3-tts)
* **ComfyUI-FLOAT (LipSync / Sincronización Labial):** [GitHub - yuvraj108c/ComfyUI-FLOAT](https://github.com/yuvraj108c/ComfyUI-FLOAT)

---

## 🛠️ Requisitos Generales
* [ComfyUI](https://github.com/comfyanonymous/ComfyUI) actualizado.
* [ComfyUI-Manager](https://github.com/ltdrdata/ComfyUI-Manager) instalado para descargar nodos faltantes de forma automática.

📺 **Canal de YouTube:** ¡Suscríbete a [PobreIA](https://www.youtube.com/@PobreIA) para ver las explicaciones en video!
