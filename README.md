# PhotoSift models

Public downloads for the PhotoSift app. The app fetches these once, on this
phone, the first time someone uses offline search, and checks each file's
SHA-256 (see `models-v1/sha256.txt`) before using it. No photos or data are
ever sent here; this repo only serves files.

- `models-v1/clip_vit_b32_image_int8.tflite`: CLIP image encoder
- `models-v1/clip_vit_b32_text_int8.tflite`: CLIP text encoder

Model: OpenAI CLIP ViT-B/32, MIT licence (https://github.com/openai/CLIP),
converted to LiteRT and quantised to int8.
