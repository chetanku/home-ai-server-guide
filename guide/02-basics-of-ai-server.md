# Part 2: Basics of AI server

*Keep it awake, bring it back after a power cut, and manage it from your other Mac.*

## Step 05 · Never sleep, restart after a power cut

**Where:** Server (M5) · **Time:** about 1 min · **needs your Mac password**

> **⚠ SERVER ONLY** On your everyday Mac: **skip this step.** Never-sleep drains laptops and keeps your Mac running all the time.

A server has to stay awake, and come back on by itself when the power returns.

💻 **Set the power rules, then show them**

```bash
sudo pmset -a sleep 0 disksleep 0 displaysleep 10 autorestart 1 womp 1 powernap 0
pmset -g
```

You'll see: In the list: `sleep 0`, `autorestart 1`, `womp 1`, `displaysleep 10`.

<details>
<summary>Explain step 05</summary>

**In plain words**

`pmset` is macOS's power settings tool. Each word is one setting.

**Each part**

- `sleep 0 · disksleep 0`: The Mac and its disk never sleep.

- `displaysleep 10`: The screen still turns off after 10 minutes.

- `autorestart 1`: Turns itself back on after a power cut.

- `womp 1`: Wakes up if something on the network asks for it.

- `powernap 0`: No background naps.

- `pmset -g`: Shows the current settings so you can check.

</details>

---

## Step 06 · Log in by itself after a restart

**Where:** Server (M5) · **Time:** about 2 min

> **⚠ SERVER ONLY** On your everyday Mac: **skip this step.** Logging in by itself is only safe with FileVault off.

oMLX and Open WebUI start when your user logs in. Auto-login does that with nobody at the keyboard.

💻 **Check FileVault is off**

```bash
fdesetup status
```

You'll see: FileVault is Off.

> ⚠️ **It says On?** macOS won't offer auto-login. Turn FileVault off first (step 01).

🖱️ System Settings → Users & Groups → **Automatically log in as**: your account

You'll see: Your account name in that menu.

<details>
<summary>Explain step 06</summary>

**In plain words**

After a restart, macOS normally waits at the login screen, and nothing you set to start at login runs. Auto-login logs your account in by itself, so the AI apps start.

**Each part**

- `fdesetup status`: Asks macOS whether FileVault disk encryption is on or off.

**Official links**

- [Apple: log in automatically](https://support.apple.com/guide/mac-help/set-your-mac-to-automatically-log-in-mchl38b4f5a4/mac)

</details>

---

## Step 07 · Remote access from the other Mac

**Where:** Server (M5), Second Mac · **Time:** about 3 min

> **⚠ SERVER ONLY** On your everyday Mac: **skip this step**, unless you really need to reach it from another Mac.

Once the server sits somewhere without a screen, this is how you manage it.

🖱️ System Settings → General → Sharing → turn on **Remote Login**

You'll see: It's its own switch, separate from Screen Sharing.

🖱️ Click ⓘ next to Remote Login → **Allow access for**: your user

🖱️ Turn on **Screen Sharing** too

💻 **From your other Mac, connect**

*Where: Second Mac*

```bash
ssh YOUR_USER@tcm-ai.local
```

You'll see: The first time it asks whether to trust the Mac: type `yes`, then your password. Type `exit` to leave.

> ⚠️ **Connection refused?** Remote Login isn't on yet.

<details>
<summary>Explain step 07</summary>

**In plain words**

Remote Login lets you open a Terminal on the server from another Mac. Screen Sharing shows the server's whole screen in a window.

**Each part**

- `ssh YOUR_USER@tcm-ai.local`: Opens a Terminal session on the server. Put your user name in place of YOUR_USER.

**Official links**

- [Apple: Remote Login (ssh)](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac)
- [Apple: Screen Sharing](https://support.apple.com/guide/mac-help/turn-screen-sharing-on-or-off-mh11848/mac)

</details>

---

## Step 08 · No surprise updates

**Where:** Server (M5) · **Time:** about 2 min

> **⚠ SERVER ONLY** On your everyday Mac: **skip this step.** Keep automatic updates on.

The server shouldn't update and restart by itself while the family is using it.

🖱️ System Settings → General → Software Update → Automatic Updates: turn **off** “Install macOS updates”

You'll see: Keep **Security Responses** on.

🖱️ System Settings → Wi-Fi → **Details…** → Private Wi-Fi address: **Fixed**

You'll see: The router always sees the same device. Leave Automatically join on.

<details>
<summary>Explain step 08</summary>

**In plain words**

You'll still update the server, just when you choose. A fixed Wi-Fi address means your router doesn't see a new device every so often.

</details>

---

[← Previous part](01-mac-setup.md) · [All parts](../README.md#the-guide) · [Next part →](03-the-ai-toolbox.md)
