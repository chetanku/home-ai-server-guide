# Part 5: Chat AI (Open WebUI)

*Install it, watch it start, set up the admin, then hand it to macOS to run in the background. It gets connected to oMLX in Part 7, once the models are in.*

## Step 17 · Install Open WebUI

**Where:** Server (M5) · **Time:** about 3 min

The chat page the family will use, like ChatGPT, but on your Mac. The oMLX key goes in at step 23, once the models are downloaded.

💻 **Install it**

```bash
uv tool install --python 3.11 open-webui
which open-webui
```

You'll see: /Users/YOUR_USER/.local/bin/open-webui

<details>
<summary>Explain step 17</summary>

**In plain words**

uv installs Open WebUI in its own sealed box, with the Python version it needs.

**Each part**

- `uv tool install --python 3.11 open-webui`: Downloads Open WebUI and everything it needs, using Python 3.11.

- `which open-webui`: Shows where it was installed, to prove it's there.

**Official links**

- [Open WebUI](https://openwebui.com)
- [Open WebUI docs](https://docs.openwebui.com)

</details>

---

## Step 18 · First start and admin account

**Where:** Server (M5), M5 · browser · **Time:** about 10 min

Run Open WebUI in this window so you can watch it start, then set it up in the browser. Keep this Terminal window open until step 19 is done.

💻 **Make the login secret**

```bash
SECRET=$(openssl rand -hex 32)
```

You'll see: Nothing. It's kept in this window only.

💻 **Start Open WebUI and watch it**

```bash
DATA_DIR=~/ai/openwebui WEBUI_SECRET_KEY=$SECRET open-webui serve --host 127.0.0.1 --port 8080
```

You'll see: It sets itself up for a few minutes, then keeps running. Leave it running.

> ⚠️ **This address works only on the M5:** `http://127.0.0.1:8080`. Not https, and not tcm-ai. Other devices come in Part 8.

🖱️ **Open `http://127.0.0.1:8080` and create the first account**

*Where: M5 · browser*

You'll see: It becomes the admin. Save the password in your password manager.

🖱️ Admin Panel → Settings → **Authentication**

*Where: M5 · browser*

You'll see: **New Sign Ups** is off.

⌨️ **Back in Terminal, press Ctrl+C**

You'll see: Open WebUI stops. Your account is saved in `~/ai/openwebui`.

> ⚠️ **Don't close the window.** The secret lives only in it, and step 19 needs it.

<details>
<summary>Explain step 18</summary>

**In plain words**

Open WebUI is only the chat page. You connect it to oMLX in step 23, once the models are downloaded. The secret signs everyone's logins. Because step 19 uses the same secret and the same data folder, you stay logged in when the background copy takes over.

**Each part**

- `SECRET=$(openssl rand -hex 32)`: Makes a long random secret and keeps it in this window. It never shows on screen.

- `DATA_DIR=… WEBUI_SECRET_KEY=$SECRET open-webui serve …`: Starts Open WebUI on this Mac only (127.0.0.1), at door 8080, keeping its data in ~/ai/openwebui.

**Forgot the admin password?**

There's no email reset on a home install. Keep it in your password manager.

**Official links**

- [Open WebUI docs](https://docs.openwebui.com)

</details>

---

## Step 19 · Run it in the background, at every login

**Where:** Server (M5) · **Time:** about 3 min

> **ⓘ OPTIONAL** On your everyday Mac: **optional.** Without it, Open WebUI only runs while its Terminal window is open. Start it again with step 18 when you need it.

A small settings file tells macOS: run Open WebUI when I log in, and restart it if it crashes. Same Terminal window as step 18.

💻 **Make the folder for background jobs**

```bash
mkdir -p ~/Library/LaunchAgents
```

You'll see: Nothing.

💻 **Write the settings file**

```bash
cat > ~/Library/LaunchAgents/local.openwebui.plist <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>local.openwebui</string>
  <key>ProgramArguments</key><array>
    <string>$HOME/.local/bin/open-webui</string>
    <string>serve</string><string>--host</string><string>127.0.0.1</string>
    <string>--port</string><string>8080</string>
  </array>
  <key>EnvironmentVariables</key><dict>
    <key>DATA_DIR</key><string>$HOME/ai/openwebui</string>
    <key>WEBUI_SECRET_KEY</key><string>$SECRET</string>
  </dict>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>StandardOutPath</key><string>$HOME/Library/Logs/openwebui.log</string>
  <key>StandardErrorPath</key><string>$HOME/Library/Logs/openwebui.log</string>
</dict></plist>
EOF
```

You'll see: Nothing. The file now holds your secret.

💻 **Lock the file and forget the secret**

```bash
chmod 600 ~/Library/LaunchAgents/local.openwebui.plist
unset SECRET
```

You'll see: Nothing.

💻 **Start it**

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.openwebui.plist
```

You'll see: Nothing. No message means it started.

💻 **After about a minute, check**

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080
```

You'll see: 200

> ⚠️ **000?** It's still starting: try again in 30 seconds. Still 000 after 3 minutes? `tail -20 ~/Library/Logs/openwebui.log`

🖱️ **Reload the browser tab**

*Where: M5 · browser*

You'll see: Still logged in, and the oMLX connection is still there. The background copy has taken over.

> ⚠️ **Redoing this step?** Unload the old one first: `launchctl bootout gui/$(id -u)/local.openwebui`. A new secret logs everyone out.

<details>
<summary>Explain step 19</summary>

**In plain words**

macOS runs background jobs with launchd. You give it a small file (a .plist) that says what to run and when.

**Each part**

- `mkdir -p ~/Library/LaunchAgents`: macOS's standard folder for your own background jobs. A fresh Mac may not have it yet; `-p` makes it if it's missing and does nothing if it's there.

- `cat > …plist <<EOF … EOF`: Writes the settings file: run open-webui on this Mac only at door 8080, keep data in ~/ai/openwebui, use the same secret, restart if it stops, write a log.

- `chmod 600 … · unset SECRET`: Only your account can read the file, because the secret is in it. Then the window forgets the secret.

- `launchctl bootstrap …`: Tells macOS to load the job now. It also runs at every login.

- `curl … 8080`: Asks the page for an answer code. 200 means it's up.

**Official links**

- [Apple: launchd background jobs](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)
- [Open WebUI docs](https://docs.openwebui.com)

</details>

---

[← Previous part](04-the-ai-engine-omlx.md) · [All parts](../README.md#the-guide) · [Next part →](06-pull-the-plug.md)
