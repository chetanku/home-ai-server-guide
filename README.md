# Home AI server on a Mac

This guide turns a Mac into a private AI server for your family. Everyone gets a ChatGPT-style chat page that runs on the Mac at home, and it works from phones and laptops anywhere through Tailscale. The models are free and run on your own Mac, so your chats are stored there and not with an AI company. (Web search in step 25 is optional. If you turn it on, the search terms go to the search provider.)

It's the written guide for Video 1 of my local AI series on [TheChetanMethod](https://www.youtube.com/@thechetanmethod). I built it on an M5 Ultra Mac Studio, and the guide calls that machine the server (M5). You can follow it on your everyday Mac too. Steps that differ for an everyday Mac have a note telling you what to skip or change.

Watch the video and follow along:

[![YouTube: TheChetanMethod](https://img.shields.io/badge/YouTube-TheChetanMethod-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@thechetanmethod)
[![Instagram: @thechetanmethod](https://img.shields.io/badge/Instagram-@thechetanmethod-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/thechetanmethod/)

## What you'll set up

| Tool | What it does here |
|---|---|
| [oMLX](https://github.com/jundot/omlx) | The engine that runs the models on Apple silicon |
| [Open WebUI](https://openwebui.com) | The chat page the family uses, with an account for each person |
| [Hugging Face](https://huggingface.co) | Where the models come from, downloaded with the `hf` command |
| [Tailscale](https://tailscale.com) | A private link so phones and laptops reach the chat page from anywhere |
| [Homebrew](https://brew.sh) and [uv](https://docs.astral.sh/uv/) | Install the command line tools |

The guide uses three Qwen models from the `mlx-community` group on Hugging Face: Qwen4-35B-A3B (4-bit), Qwen3.8-27B (4-bit) and Qwen3-4B-Instruct-2507 (4-bit). Models live in `~/ai/models/mlx-community`, and Open WebUI keeps its data in `~/ai/openwebui`.

To compare how fast different models are and how well they answer, I made a free tool called [Race](https://github.com/chetanku/race).

## How to read each step

Each step says where you do it (the server, a browser on the server, a second Mac, a phone) and roughly how long it takes. The symbols mean:

- 💻 paste the command in Terminal
- 🖱️ click
- ⌨️ type on the keyboard
- ⏳ wait

Under each action, "You'll see" tells you what should happen, so you know it worked before you move on. Open "Explain step" under a step for what each part of a command does and links to the official docs.

## The guide

1. [Mac setup](guide/01-mac-setup.md): Setup Assistant, name the Mac, install all updates, record the specs
2. [Basics of an AI server](guide/02-basics-of-ai-server.md): never sleep, restart after a power cut, log in by itself, remote access from your other Mac, no surprise updates
3. [The AI toolbox](guide/03-the-ai-toolbox.md): command line tools, Homebrew, everyday tools, one folder for everything AI, Hugging Face
4. [The AI engine (oMLX)](guide/04-the-ai-engine-omlx.md): install oMLX, lock it with API keys, start it at every login
5. [Chat AI (Open WebUI)](guide/05-chat-ai-open-webui.md): install Open WebUI, create the admin account, run it in the background at every login
6. [Pull the plug](guide/06-pull-the-plug.md): restart and watch both apps come back on their own
7. [The AI models](guide/07-the-ai-models.md): download three models, load and pin them, first chat, family accounts, web search (optional)
8. [Tailscale, AI anywhere](guide/08-tailscale-ai-anywhere.md): install Tailscale, stop the server dropping off, publish only the chat page
9. [AI on every device](guide/09-ai-on-every-device.md): phones
10. [How fast is our AI?](guide/10-how-fast-is-our-ai.md): run oMLX's built-in benchmark

[Official links](guide/official-links.md) lists every tool's own site and docs in one place.

## Before you start

- The guide uses `tcm-ai` as the server's name. If you pick another name in step 2, use yours wherever the guide says `tcm-ai`.
- Keep a password manager open. You'll save the Mac password, the oMLX API keys and the Open WebUI admin login in it.
- Step 1 turns FileVault off so the server can start by itself after a power cut. Keep FileVault on if you're following along on your everyday Mac.

## Logos

The logos in `assets/logos` belong to their owners and are only used to name each tool. [SOURCES.md](assets/logos/SOURCES.md) lists where each one came from.
