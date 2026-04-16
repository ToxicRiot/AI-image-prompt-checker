## PromptChecker (Windows)

PromptChecker extracts prompt and generation settings from AI-generated images.

It supports:
- desktop app (`Tkinter`)
- web app (`FastAPI`)
- desktop UX features: drag-and-drop, thumbnail preview, copy prompt, export JSON report

## Quick Start (Recommended)

### Run desktop app
Double-click:
- `Run PromptChecker.bat`

### Run web app
Double-click:
- `Run Web Checker.bat`

Both scripts automatically:
- create `.venv` (first run only)
- install/update dependencies
- start the app

## Build a shareable EXE

Run:

```bat
build_windows.bat
```

Output:
- `dist\PromptChecker.exe`

This is the file you can share with other Windows users.

## What to include in ZIP for sharing

Minimum:
- `PromptChecker.exe`
- optional `README.txt`

Do not include:
- `.venv`
- source code
- `requirements.txt`
- `build` folder

Suggested ZIP layout:
- `PromptChecker-v1.0.0/`
- `PromptChecker-v1.0.0/PromptChecker.exe`
- `PromptChecker-v1.0.0/README.txt`

## Metadata support

Commonly supported:
- Stable Diffusion / Automatic1111 (`parameters` in PNG metadata)
- ComfyUI (`prompt` JSON / `workflow` metadata)
- basic EXIF text fields from JPG/WebP when present

## Important note

If a platform/app stripped image metadata during upload/export, prompt/settings cannot be recovered.

