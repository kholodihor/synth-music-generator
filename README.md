# Synth Music Generator (ACE-Step + Qwen + SDXL)

A GPU-powered music generation microservice built on:

- ACE-Step (music generation) for turning tags + lyrics into WAV audio
- Qwen2-7B-Instruct (prompt + lyrics authoring)
- SDXL-Turbo (album cover art generation)
- Cloudinary (hosting generated audio + images)
- Modal (serverless GPU runtime + FastAPI endpoints)

Core service code lives in `main.py`, with LLM prompt templates in `prompts.py`.


## Features

- Text-to-music with optional custom lyrics or LLM-generated lyrics
- Automatic tag prompt generation from natural language descriptions
- Automatic genre/category extraction for the generated track
- Cover image generation ("album art") via SDXL-Turbo
- Uploads audio and images to Cloudinary and returns public URLs
- Exposes simple JSON APIs via Modal FastAPI endpoints


## High-level Architecture

```
User ➜ FastAPI endpoints (Modal) ➜
  • Qwen2-7B-Instruct:
      - Generate structured tags from free-text
      - Generate song lyrics with [verse]/[chorus]/[bridge]
  • ACE-Step Pipeline:
      - Generate music WAV from tags + lyrics
  • SDXL-Turbo:
      - Create cover image from prompt
  • Cloudinary:
      - Host audio (.wav as video resource) and image

Caching:
  • Modal volumes for ACE-Step models and Hugging Face cache
```


## Requirements

- Python 3.10+
- Modal account + CLI (https://modal.com)
- Cloudinary account (https://cloudinary.com)
- GPU available via Modal for inference (configured as `L40S` in `main.py`)

Python packages used by the container are in `requirements.txt`:

- transformers, diffusers, torch, pydantic, cloudinary

For local CLI use and example requests you will also want:

- modal-client (Modal CLI/runtime)
- requests (used by `main()` local entrypoint)

Install locally (host):

```bash
pip install modal requests
```


## Environment and Secrets

The service expects Cloudinary credentials to be provided as environment variables. In code we load them once per container in `MusicGenServer.load_model()`:

- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- Optional: `CLOUDINARY_FOLDER` (defaults to `music-generator`)

These are injected through a Modal Secret named `music-gen-secret`:

```python
music_gen_secrets = modal.Secret.from_name("music-gen-secret")
```

Create the secret in Modal and include the keys above.

Model caches are persisted via Modal Volumes:

- `/models` ➜ volume name: `ace-step-models`
- `/.cache/huggingface` ➜ volume name: `qwen-hf-cache`

Modal will create them on first run (`create_if_missing=True`).


## Running

There are two common ways to run this project with Modal.

### 1) Quick local smoke test (runs the `main()` entrypoint)

`main()` spins up the server class locally inside a Modal container, obtains a temporary web URL for the `generate_with_described_lyrics` endpoint, and then sends a POST to it.

```bash
modal run main.py::main
```

You should see a success line printed with Cloudinary URLs and categories.

### 2) Serve the API for interactive development

```bash
modal serve main.py
```

Modal will provide public endpoint URLs for the FastAPI routes while your session is running.

### 3) Deploy (long-lived)

```bash
modal deploy main.py
```

Modal will host the endpoints and scale as configured in the `@app.cls` decorator (GPU `L40S`, `scaledown_window=15`).


## API Reference

All endpoints are defined inside the `MusicGenServer` class in `main.py` using `@modal.fastapi_endpoint(method="POST")`.

Common generation parameters (inherited by requests):

- `audio_duration` (float, seconds, default 180.0)
- `seed` (int, default -1 for random)
- `guidance_scale` (float, default 15.0)
- `infer_step` (int, default 60)
- `instrumental` (bool, default False)

Response when uploading to Cloudinary:

```json
{
  "s3_key": "https://.../audio.wav",          // public audio URL
  "cover_image_s3_key": "https://.../img.png", // public image URL
  "categories": ["Pop", "Electronic", "80s"]
}
```

### POST /generate

- Demo/test endpoint that returns base64-encoded audio directly.
- Response schema: `{ "audio_data": "<base64-wav>" }`

Example curl:

```bash
curl -X POST "<modal-given-url>/generate" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### POST /generate_from_description

- Input: a natural language description. The service will:
  - Generate a structured tag prompt via Qwen
  - Optionally generate lyrics via Qwen (unless `instrumental` is true)
  - Generate audio (ACE-Step) and cover image (SDXL-Turbo)
  - Upload both to Cloudinary and return public URLs + categories

Request body (Pydantic: `GenerateFromDescriptionRequest` in `main.py`):

```json
{
  "full_described_song": "Melodic techno, dark, 124 bpm, minor key, driving", 
  "audio_duration": 180.0,
  "seed": -1,
  "guidance_scale": 15.0,
  "infer_step": 60,
  "instrumental": false
}
```

### POST /generate_with_lyrics

- Input: explicit tag prompt and explicit lyrics (no LLM lyrics generation).
- Request body (Pydantic: `GenerateWithCustomLyricsRequest`):

```json
{
  "prompt": "melodic techno, male vocal, minor key, 124 bpm, synthesizer, atmospheric",
  "lyrics": "[verse] ... [chorus] ...",
  "audio_duration": 180.0,
  "seed": -1,
  "guidance_scale": 15.0,
  "infer_step": 60,
  "instrumental": false
}
```

### POST /generate_with_described_lyrics

- Input: explicit tag prompt and only a description of lyrics. The service will generate actual lyrics from the description.
- Request body (Pydantic: `GenerateWithDescribedLyricsRequest`):

```json
{
  "prompt": "rave, funk, 140 bpm, disco",
  "described_lyrics": "lyrics about water bottles",
  "audio_duration": 180.0,
  "seed": -1,
  "guidance_scale": 15.0,
  "infer_step": 60,
  "instrumental": false
}
```


## Notes on Models and Assets

- ACE-Step is installed into the image at build time: the image clones `https://github.com/ace-step/ACE-Step.git` and runs `pip install .`. You do not need ACE-Step checked into this repo to run on Modal, though we keep `ACE-Step/` here for reference and local exploration.
- Hugging Face models (Qwen2-7B-Instruct and SDXL-Turbo) are cached under `/.cache/huggingface` (Modal volume).
- Initial runs will download several GB of models; subsequent runs are faster thanks to volumes.


## Prompts

Prompt templates live in `prompts.py`:

- `PROMPT_GENERATOR_PROMPT`: converts free-text descriptions to comma-separated tags (genre, vocal type, instruments, mood/energy, tempo/key when available)
- `LYRICS_GENERATOR_PROMPT`: instructs the LLM to produce structured lyrics using [verse]/[chorus]/[bridge]/[intro]/[outro]


## Acknowledgements

- Music generation by [ACE-Step](https://github.com/ace-step/ACE-Step)
- LLM by [Qwen2-7B-Instruct](https://huggingface.co/Qwen/Qwen2-7B-Instruct)
- Cover art by [SDXL-Turbo](https://huggingface.co/stabilityai/sdxl-turbo)
- Hosting by [Cloudinary](https://cloudinary.com)
- Serverless GPUs by [Modal](https://modal.com)


## Development Tips

- Keep your Modal CLI logged in: `modal token new`
- If Cloudinary uploads fail, verify your secret `music-gen-secret` and environment variables
- If first runs are slow, it’s likely model downloads. Volumes will speed up subsequent runs
- Costs: You pay for Modal GPU time and Cloudinary storage/transfer—monitor usage
