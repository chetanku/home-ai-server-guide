# Part 4: The AI engine (oMLX)

*oMLX loads the models and answers. By the end of this part it runs in the background and starts at every login.*

## Step 14 · Install the oMLX app

**Where:** Server (M5) · **Time:** about 5 min

The oMLX app sits in the menu bar and restarts the server if it crashes. Its Welcome screen sets the models folder and your main key.

🖱️ **In Safari, open the oMLX releases page**

You'll see: github.com/jundot/omlx/releases. The newest release is at the top.

🖱️ **Download `oMLX-<version>-macos26-27.dmg`**

> ⚠️ **Ignore the .whl files.** Those are Python packages, not the app.

🖱️ Open it, drag **oMLX** to Applications, open it, click **Get Started**

You'll see: **Set up your local server**, with Port, Model Directory and API Key.

🖱️ Model Directory: **Browse…** → `~/ai/models/mlx-community`. Leave Port at `8000`.

You'll see: In the file picker press ⌘⇧G and type `~/ai/models/mlx-community`. Models come in Part 7.

🖱️ API Key: click **Generate a random key**. Copy it into your password manager as **oMLX main key**, then **Start Server**

You'll see: **All set!** Server started. Dashboard is ready.

This key is also your web dashboard password.

> ⚠️ **On camera:** the key shows in plain text. Blur it in the edit. Want the key never on screen? Run `openssl rand -hex 24 | pbcopy` in Terminal and paste that instead.

<details>
<summary>Explain step 14</summary>

**In plain words**

oMLX is the engine: it loads a model into memory and answers questions. It's built on Apple's MLX, so it uses the Mac's GPU and shared memory well. 127.0.0.1 means it only listens to this Mac; nothing else on your network can reach it.

**What about the app window?**

You only need it once, for the Welcome screen. After that everything happens in the web dashboard: Dashboard, Models, Settings, Logs, Bench and Chat along the top.

**Official links**

- [oMLX on GitHub](https://github.com/jundot/omlx)
- [oMLX website](https://omlx.ai)
- [oMLX downloads (.dmg)](https://github.com/jundot/omlx/releases)

</details>

---

## Step 15 · Lock it with API keys

**Where:** Server (M5) · **Time:** about 5 min

An API key is a password for programs. The main key is yours; Open WebUI gets its own sub-key, made in the oMLX web dashboard.

| Key | Where it lives | Used by |
|---|---|---|
| oMLX main key | Welcome screen → API Key (step 14) | You: the oMLX dashboard and your checks |
| oMLX openwebui sub-key | Dashboard → Settings → Auth & Info → Additional API Keys | Open WebUI only |

🖱️ Click **Open Web Dashboard**

*Where: M5 · browser*

You'll see: The oMLX dashboard, already signed in.

> ⚠️ **Login page instead?** Paste the **main key**, tick **Stay signed in for 30 days**, **Sign in**.

🖱️ Safari → File → **Add to Dock**

You'll see: The dashboard in its own window, with a Dock icon. Step 22 uses it.

🖱️ **Settings** → Global Settings → **Auth & Info**: **Disable all authentication** and **Allow inference without API key** both off

You'll see: Both switches off. They are off by default.

🖱️ **Additional API Keys** → **Add** → Name `openwebui` → click **Generate random key**. Copy it into your password manager as **oMLX openwebui sub-key**, then **Create**

You'll see: A row named **openwebui**, with the key hidden after its first 4 characters.

> ⚠️ **On camera:** the key shows in plain text. Blur it in the edit. Want the key never on screen? Run `openssl rand -hex 24 | pbcopy` in Terminal and paste that instead.

<details>
<summary>Explain step 15</summary>

**In plain words**

Without a key, anyone who can reach oMLX could use it. The sub-key can use the models but can't change oMLX's settings, and you can cancel it alone without changing the main key.

**Each part**

- `openssl rand -hex 24 | pbcopy`: Makes 48 random characters and puts them straight on the clipboard, so the key never shows on screen.

**Why does a browser page open?**

In oMLX 0.8.5, the web dashboard is where you sign in, make sub-keys (Additional API Keys), and load and pin models. Add to Dock turns that page into its own app window. In Chrome: ⋮ → Cast, save, and share → Install page as app.

**Official links**

- [oMLX on GitHub](https://github.com/jundot/omlx)

</details>

---

## Step 16 · Start oMLX at every login, then check it

**Where:** Server (M5) · **Time:** about 3 min

> **ⓘ OPTIONAL** On your everyday Mac: **the login item is optional.** Open oMLX yourself when you need it. Still do the key check.

macOS opens the oMLX app at login, and the app starts its server by itself. That second part is on by default, so there is nothing to switch.

🖱️ System Settings → General → Login Items & Extensions → Open at Login → **+** → oMLX

You'll see: oMLX in the Open at Login list.

> ⚠️ **oMLX has no launch-at-login switch of its own.** This list is the only way.

💻 Check the lock with **either key**: your main key or the **openwebui** sub-key

```bash
read -s "OMLX_KEY?Paste your main key or the openwebui sub-key: "; echo
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/v1/models
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/v1/models -H "Authorization: Bearer $OMLX_KEY"
unset OMLX_KEY
```

You'll see: 401

200

401 = no key, refused. 200 = your key works. You can paste all four lines at once: Terminal waits at the hidden prompt. Both keys can use the models; only the main key can open the dashboard and change settings.

> ⚠️ **000?** oMLX isn't running. Open it from Applications.

<details>
<summary>Explain step 16</summary>

**In plain words**

After a restart, three things happen in a chain: the Mac logs in by itself (step 06), macOS opens the oMLX app (the login item), and the app starts its server (the startup switch). The check proves oMLX refuses anyone without a key, and that your key works.

**Each part**

- `read -s "OMLX_KEY?…"`: Asks you to paste a key, hides it as you paste, and keeps it for the next lines.

- `curl … /v1/models`: Asks oMLX for its models and prints only the answer code.

- `-H "Authorization: Bearer $OMLX_KEY"`: Sends the key with the question.

- `unset OMLX_KEY`: Forgets the key, so it isn't left in the Terminal window.

**Official links**

- [oMLX on GitHub](https://github.com/jundot/omlx)
- [Apple: open items at login](https://support.apple.com/guide/mac-help/open-items-automatically-when-you-log-in-mh15189/mac)

</details>

---

[← Previous part](03-the-ai-toolbox.md) · [All parts](../README.md#the-guide) · [Next part →](05-chat-ai-open-webui.md)
