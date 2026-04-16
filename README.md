🔍 PromptChecker
I built PromptChecker because I was tired of the "metadata scavenger hunt." Whether it’s a complex ComfyUI workflow or a standard Automatic1111 (A1111) generation, sometimes you just want to see the prompt and the seed without launching a heavy application or hunting through logs.

This is a simple, honest tool designed to solve that specific pain point. It extracts prompts, samplers, and settings from AI-generated images and presents them in a clean, human-readable way.

✨ Key Features
Zero-Effort Inspection: Just drag and drop an image to see exactly how it was made.

Multi-Platform Support: Includes both a Desktop App (Tkinter) for quick local use and a Web App (FastAPI) if you prefer a browser interface.

Workflow Preservation: Supports the prompt JSON and workflow metadata from ComfyUI, plus the standard parameters chunk from A1111.

Shareable Reports: Export settings to JSON if you need to document your process or share it with others.

Portability: Includes a script to bundle the app into a single .exe for easy sharing.

🚀 Quick Start
You don't need to manually set up Python environments; I've automated the boring parts.

For Desktop (Recommended)
Download the repository.

Double-click Run PromptChecker.bat.

Note: On the first run, it will automatically create a virtual environment and install what it needs.

For Web UI
Double-click Run Web Checker.bat.

Open your browser to the local address provided (usually http://127.0.0.1:8000).

🛠 Metadata Compatibility
Stable Diffusion / A1111: Reads the parameters metadata in PNGs.

ComfyUI: Parses the full JSON workflow and prompt data.

JPG/WebP: Supports basic EXIF text fields when available.

[!IMPORTANT]
Honest Limitation: If you downloaded an image from a platform that strips metadata (like Discord, Twitter/X, or some hosting sites), this tool—and any other tool—cannot recover the prompt. The data must be present in the file.

📦 Sharing the App
If you want to give this to a friend who doesn't have Python installed:

Run build_windows.bat.

Go to the dist/ folder and grab PromptChecker.exe.

Zip it up with a simple README.txt and you're good to go!