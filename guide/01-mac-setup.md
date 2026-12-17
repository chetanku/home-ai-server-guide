# Part 1: Mac Setup

*Choices you make once, by hand, on a freshly wiped Mac.*

## Step 01 · Setup Assistant

**Where:** Server (M5) · **Time:** about 10 min

> **⚠ SERVER CHOICES** On your everyday Mac: do this step, but **keep FileVault ON** and sign in with your normal Apple ID.

The first screens after a wipe. A few of these choices matter for a server.

🖱️ **Join your home Wi-Fi**

You'll see: macOS remembers it for the whole Mac, so after a restart it reconnects before anyone logs in.

⌨️ **Create your admin account**

You'll see: Use a strong password and save it in your password manager.

🖱️ **Apple ID: skip it**

You'll see: Or use a separate Apple ID for the server, not your personal one.

🖱️ **FileVault: leave it off**

> ⚠️ **Why off?** With FileVault on, after a power cut the Mac waits at a password screen and nothing starts.

🖱️ **Analytics, Siri, Location: off**

<details>
<summary>Explain step 01</summary>

**In plain words**

Setup Assistant is the welcome wizard macOS shows after a wipe. For a server, two choices matter: FileVault (disk encryption) stays off so the Mac can start by itself after a power cut, and the admin password goes into your password manager.

**Is FileVault off unsafe?**

FileVault protects the disk if the Mac is stolen. A server that has to restart by itself can't use it, because FileVault waits for a password at every start. Keep the Mac somewhere safe instead.

**Official links**

- [Apple: FileVault](https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac)

</details>

---

## Step 02 · Name the Mac

**Where:** Server (M5) · **Time:** about 1 min · **needs your Mac password**

> **ⓘ OPTIONAL** On your everyday Mac: **you can skip this.** Then wherever the guide says `tcm-ai`, use your Mac's own name (System Settings → General → Sharing).

The name is how your other devices find the server: ssh and Screen Sharing now, and the family's address in Part 8. Pick it once; changing it later breaks those addresses.

💻 **Set the name to tcm-ai**

```bash
sudo scutil --set ComputerName "tcm-ai"
sudo scutil --set HostName "tcm-ai"
sudo scutil --set LocalHostName "tcm-ai"
```

You'll see: **Password:** type your Mac password (nothing shows as you type), then nothing else. No message means it worked.

<details>
<summary>Explain step 02</summary>

**In plain words**

Your Mac has three names. Setting all three to the same word keeps it simple: other Macs reach it as `tcm-ai.local` at home, and Tailscale uses `tcm-ai` for the family's link. Do it before the updates, so the restart brings it back under the new name.

**Each part**

- `sudo`: Runs the command as the admin. That's why it asks for your password once.

- `scutil --set ComputerName`: The friendly name you see in Finder and Sharing.

- `scutil --set HostName`: The name Terminal and network tools use.

- `scutil --set LocalHostName`: The name other devices at home use: tcm-ai.local.

</details>

---

## Step 03 · Install all updates

**Where:** Server (M5) · **Time:** about 10 to 40 min · **needs your Mac password**

> **ⓘ OPTIONAL** On your everyday Mac: **save your work first**, because this command restarts the Mac by itself. Or update from System Settings → General → Software Update when it suits you, and skip any big macOS upgrade you don't want yet.

Build on the macOS version you'll keep, so nothing updates under you halfway through.

💻 **List and install every update**

```bash
softwareupdate --list
sudo softwareupdate --install --all --restart
```

You'll see: **No new software available**, or it installs and restarts the Mac.

> ⚠️ **It restarted?** Run the same two lines again until it says no new software.

<details>
<summary>Explain step 03</summary>

**In plain words**

This is the same as System Settings → Software Update, done from Terminal so it can restart by itself.

**Each part**

- `softwareupdate --list`: Shows what updates are waiting.

- `sudo softwareupdate --install --all --restart`: Installs all of them and restarts if needed. Needs your password.

**Official links**

- [Apple: update macOS](https://support.apple.com/en-us/108382)

</details>

---

## Step 04 · Record the specs

**Where:** Server (M5) · **Time:** about 1 min

Note the chip, memory and disk. Memory decides which models fit.

💻 **Show the chip, memory, GPU and disk**

```bash
system_profiler SPHardwareDataType | grep -E "Model Name|Chip|Total Number of Cores|Memory:"
system_profiler SPDisplaysDataType | grep -E "Chipset Model|Type: GPU|Total Number of Cores"
df -h /
```

You'll see: Model, chip, CPU cores and memory; then the GPU and its cores; then the disk size and free space.

> ⚠️ **On camera:** keep the filters. Without them, and in About This Mac, the serial number shows.

<details>
<summary>Explain step 04</summary>

**In plain words**

`system_profiler` prints everything macOS knows about the hardware. The `grep` part keeps only the lines worth showing, so the serial number and hardware IDs never appear.

**Each part**

- `system_profiler SPHardwareDataType | grep …`: Chip, CPU cores and memory.

- `system_profiler SPDisplaysDataType | grep …`: The GPU and its core count.

- `df -h /`: How big the disk is and how much is free.

</details>

---

[All parts](../README.md#the-guide) · [Next part →](02-basics-of-ai-server.md)
