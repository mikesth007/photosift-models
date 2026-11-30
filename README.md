# PhotoSift models

Public downloads for the PhotoSift app. The app fetches these once, on this
phone, the first time someone uses offline search, and checks each file's
SHA-256 (see `models-v2/sha256.txt`) before using it. No photos or data are
ever sent here; this repo only serves files.

- `models-v2/clip_vit_b32_image_int8.tflite`: CLIP image encoder
- `models-v2/clip_vit_b32_text_int8.tflite`: CLIP text encoder

`models-v2` holds the same weights as `models-v1`, re-saved with every weight
inside the .tflite file itself. The v1 files keep their weights in an area
after the model (buffer offsets), which the LiteRT runtime in the app can't
read ("Input tensor ... lacks data"), so search never worked on phones. v1 is
kept only so older app builds don't get a 404.

Model: OpenAI CLIP ViT-B/32, MIT licence (https://github.com/openai/CLIP),
converted to LiteRT and quantised to int8.
