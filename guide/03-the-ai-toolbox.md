# Part 3: The AI toolbox

*The tools every later step uses, and one folder for all AI data.*

## Step 09 · Command line tools

**Where:** Server (M5) · **Time:** about 5 min

Apple's free developer kit. Homebrew, in the next step, needs it.

💻 **Open Terminal and paste**

```bash
xcode-select --install
```

You'll see: A window asking to install the tools.

🖱️ **Click Install, then Agree**

You'll see: A progress bar. It downloads about 1 GB, then says **The software was installed**. Click Done.

> ⚠️ **No window?** If Terminal says the tools are already installed, skip to step 10.

<details>
<summary>Explain step 09</summary>

**In plain words**

Many Terminal tools are built on your Mac when you install them. Apple's command line tools are the kit that does the building. They're free, they come from Apple, and you never open them yourself.

**Each part**

- `xcode-select --install`: Asks macOS to fetch Apple's command line tools. It opens Apple's normal installer window.

**Is it safe?**

Yes. It's Apple software, downloaded from Apple.

**Official links**

- [Apple: Command Line Tools](https://developer.apple.com/xcode/resources/)

</details>

---

## Step 10 · Homebrew

**Where:** Server (M5) · **Time:** about 5 min · **needs your Mac password**

An App Store for Terminal. After this, installing any tool is one short command.

💻 **Paste the installer**

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

You'll see: ==> Checking for `sudo` access…

Password:

⌨️ **Type your Mac password, press Return**

You'll see: ==> This script will install: …

Press RETURN/ENTER to continue

> ⚠️ **Nothing appears as you type.** No dots either. That's normal.

⌨️ **Press Return again and wait 2 to 5 min**

You'll see: ==> Installation successful!

==> Next steps: …

Skip its “Next steps”. The next row does the same thing.

💻 **Tell Terminal where Homebrew is**

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

You'll see: Nothing. No message means it worked.

💻 **Check it works**

```bash
brew --version
```

You'll see: Homebrew 7.x.x

Any version number is fine.

> ⚠️ **command not found: brew?** Paste the row above again, then this one.

<details>
<summary>Explain step 10</summary>

**In plain words**

Homebrew is a free installer for Terminal tools. You ask for a tool by name, and Homebrew downloads it, sets it up and keeps it updated. The next steps use it to install everything else.

**Each part**

- `/bin/bash -c "$(curl … install.sh)"`: **curl** downloads Homebrew's official install script. **bash** runs it. It asks for your password once, because it makes its own folder at `/opt/homebrew`.

- `echo '…' >> ~/.zprofile`: Adds one line to a small file Terminal reads every time it opens. That line says where Homebrew is, so every new window can find it.

- `eval "$(…brew shellenv)"`: Does the same for the window that's already open, so you don't have to reopen Terminal.

- `brew --version`: Asks Homebrew for its version. If it answers, it's installed and Terminal can find it.

**Why my password?**

Making the `/opt/homebrew` folder needs admin rights, once. macOS checks the password; Homebrew never stores it.

**Is it safe?**

The script comes from Homebrew's official GitHub, and it's the same command shown on brew.sh.

**Official links**

- [Homebrew](https://brew.sh)

</details>

---

## Step 11 · Everyday tools

**Where:** Server (M5) · **Time:** about 3 min

Five small tools the rest of the build uses, all installed in one line.

💻 **Install them**

```bash
brew install git uv jq macmon fastfetch
uv tool update-shell
```

You'll see: Homebrew lists each tool as it installs, then uv says it updated your shell.

🖱️ **Close this Terminal window and open a new one**

You'll see: A fresh window picks up the new settings.

💻 **Check**

```bash
fastfetch --structure OS:Host:CPU:GPU:Memory:Disk
uv --version
```

You'll see: A tidy spec screen, then `uv` and a version number.

> ⚠️ **On camera:** the `--structure` part hides your local IP address.

<details>
<summary>Explain step 11</summary>

**In plain words**

Each of these is a small helper. You'll mostly use uv; the others show information.

**Each part**

- `git`: Downloads code projects. Some installers need it.

- `uv`: Installs Python apps, each in its own sealed box, so they can't break each other. Open WebUI and hf use it.

- `jq`: Makes the data some tools print readable.

- `macmon`: Shows the GPU, memory and power use live.

- `fastfetch`: Shows the Mac's specs as a neat screen, good for camera.

- `uv tool update-shell`: uv keeps the apps it installs in `~/.local/bin`. This tells Terminal to look there, so you can type `hf` and `open-webui` by name. It works from the next new window.

**Official links**

- [uv (Astral)](https://docs.astral.sh/uv/)
- [Git](https://git-scm.com)
- [jq](https://jqlang.org)
- [macmon](https://github.com/vladkens/macmon)
- [fastfetch](https://github.com/fastfetch-cli/fastfetch)

</details>

---

## Step 12 · One folder for everything AI

**Where:** Server (M5) · **Time:** about 1 min

Models and chat data in one place: one folder to back up.

💻 **Make the folders**

```bash
mkdir -p ~/ai/models/mlx-community ~/ai/openwebui
ls ~/ai
```

You'll see: models openwebui

<details>
<summary>Explain step 12</summary>

**In plain words**

`~` means your home folder. Logs and caches stay where each app normally puts them.

**Each part**

- `mkdir -p …`: Makes `~/ai/models/mlx-community` for the models and `~/ai/openwebui` for chat data, plus any folders around them.

- `ls ~/ai`: Lists what's inside, to check.

</details>

---

## Step 13 · Hugging Face, where models come from

**Where:** Server (M5) · **Time:** about 3 min

Hugging Face is the public library where AI models are published. hf is its downloader.

💻 **Install the hf downloader**

```bash
uv tool install --python 3.12 huggingface_hub
hf --help | head -3
```

You'll see: Installed 2 executables: hf, tiny-agents

Then the first lines of hf's help. You only need `hf`.

> ⚠️ **command not found?** Open a new Terminal window and try again.

💻 **Optional: sign in to Hugging Face**

```bash
hf auth login
```

You'll see: It asks for a token. Paste a **read** token from huggingface.co → Settings → Access Tokens (nothing shows as you paste). Answer `n` to “Add token as git credential?”

> ⚠️ **On camera:** never show the token page or the token. Do this off camera, or blur it.

💻 **Check who you're signed in as**

```bash
hf auth whoami
```

You'll see: Your Hugging Face user name.

<details>
<summary>Explain step 13</summary>

**In plain words**

oMLX runs models but doesn't make them. They come from Hugging Face, a bit like an app store for models. The ones we use are free and need no account. In Part 7, hf saves them into `~/ai/models/mlx-community`, where oMLX finds them.

**Each part**

- `uv tool install --python 3.12 huggingface_hub`: Installs Hugging Face's official tool. `--python 3.12` makes uv use a current Python; without it, uv picks the Mac's old built-in one and you get an outdated hf.

- `hf --help | head -3`: Shows the first three lines of its help, to prove it's installed.

- `hf auth login`: Saves your token in a private file, so you don't paste it again. It's better than putting the token in a command, which stays in Terminal's history.

- `hf auth whoami`: Shows which account you're signed in as.

**Do I need to sign in?**

No. The three models we use are public. Signing in gives you higher download limits, and you need it for gated models like Llama or Gemma.

**Updating hf later**

Ignore any “pip install -U” hint. uv manages it: `uv tool upgrade huggingface_hub`.

**Official links**

- [Hugging Face](https://huggingface.co)
- [Hugging Face: the hf command](https://huggingface.co/docs/huggingface_hub/guides/cli)
- [Hugging Face: access tokens](https://huggingface.co/docs/hub/security-tokens)

</details>

---

[← Previous part](02-basics-of-ai-server.md) · [All parts](../README.md#the-guide) · [Next part →](04-the-ai-engine-omlx.md)
