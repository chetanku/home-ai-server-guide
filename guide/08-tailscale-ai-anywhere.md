# Part 8: Tailscale - AI Anywhere

*Reach it from a hotel, school or a phone on mobile data, without opening anything on your router.*

## Step 26 · Install Tailscale and keep it running

**Where:** Server (M5) · **Time:** about 5 min

Tailscale is a private network between your own devices.

💻 **Install it**

```bash
brew install --cask tailscale-app
```

You'll see: Tailscale in Applications.

🖱️ Open Tailscale, allow the **VPN configuration** and the **system extension**

You'll see: System Settings → General → Login Items & Extensions → Network Extensions.

🖱️ **Sign in**

You'll see: The M5 shows as **tcm-ai**.

> ⚠️ **It shows tcm-ai-1?** An old tcm-ai is still in your account. Remove it under Machines, then rename this one.

🖱️ Login Items & Extensions → **Open at Login** → **+** → Tailscale

You'll see: And its **Background** switch on.

> ⚠️ **Don't rely on Tailscale's own checkbox.** It gave “Start on Login could not be set”.

🖱️ Tailscale Settings → CLI integration → **Add tailscale command to PATH**

You'll see: Then open a new Terminal window.

💻 **Check**

```bash
tailscale status
tailscale ip -4
```

You'll see: `tcm-ai` in the list and an address starting with `100.`

<details>
<summary>Explain step 26</summary>

**In plain words**

Tailscale is a private line between your own devices (the 100.x addresses). Only traffic to those devices uses it; normal browsing doesn't. It's encrypted end to end: Tailscale sees which devices are online, not what you send.

**Each part**

- `brew install --cask tailscale-app`: Installs the Tailscale Mac app.

- `tailscale status`: Lists your devices and whether they're online.

- `tailscale ip -4`: Shows this Mac's private Tailscale address.

**Apple says the VPN “may be monitored”?**

That's the same text for every VPN. Check with “what is my IP”: it doesn't change, because no exit node is on.

**Official links**

- [Tailscale](https://tailscale.com)
- [Tailscale downloads](https://tailscale.com/download)

</details>

---

## Step 27 · Stop the server from dropping off

**Where:** Any browser · **Time:** about 1 min

> **⚠ SERVER ONLY** On your everyday Mac: **skip this step.** Key expiry off is for the always-on server only.

Devices must sign in again every 180 days. Turn that off for the server only.

🖱️ login.tailscale.com → **Machines** → tcm-ai → **⋯** → **Disable key expiry**

You'll see: The expiry date is gone from tcm-ai's row.

<details>
<summary>Explain step 27</summary>

**In plain words**

If you skip this, the server drops off Tailscale about 180 days after you signed in, and the family's link stops working until someone signs in at the M5. The setting can't be switched off for the whole account, only per machine. Phones and laptops can keep it: they just ask you to sign in again.

**Official links**

- [Tailscale key expiry](https://tailscale.com/kb/1028/key-expiry)

</details>

---

## Step 28 · Publish only the chat page

**Where:** Server (M5) · **Time:** about 3 min

> **ⓘ OPTIONAL** On your everyday Mac: **optional.** Only needed to open the chat page from your phone or other devices. If you do it, still untick Funnel.

Give the chat page (door 8080) a private web address only your devices can open. oMLX (8000) stays private.

💻 **Publish door 8080**

```bash
tailscale serve --bg 8080
```

You'll see: **First time ever:** “Serve is not enabled on your tailnet” and a link. **Done it before:** it prints the address straight away; skip the next row.

🖱️ First time only: open the link. Keep **HTTPS** ticked, **untick Funnel**, confirm. Then run the command again

*Where: Any browser*

> ⚠️ **Funnel starts ticked.** Funnel would put the page on the public internet.

💻 **Check it's private**

```bash
tailscale serve status
```

You'll see: https://tcm-ai.YOUR_TAILNET.ts.net (tailnet only)

|-- / proxy http://127.0.0.1:8080

“tailnet only” means only your devices. Open the address: the login page, with a padlock.

<details>
<summary>Explain step 28</summary>

**In plain words**

A port is a numbered door on the Mac. Serve gives door 8080 a proper https address that works only inside your tailnet. The Serve setting belongs to your Tailscale account, not the Mac, so you only see the opt-in page once.

**Each part**

- `tailscale serve --bg 8080`: Shares door 8080 with your own devices, in the background, and keeps doing it after restarts.

- `tailscale serve status`: Shows what's being shared and who can reach it.

**Is the address public?**

Certificate names go to a public log, so the address can be found. The page still only opens on devices in your tailnet.

**What would Funnel say?**

“Available on the internet”. Yours says “Available within your tailnet”.

**Official links**

- [Tailscale Serve](https://tailscale.com/kb/1312/serve)
- [Tailscale HTTPS certificates](https://tailscale.com/kb/1153/enabling-https)

</details>

---

[← Previous part](07-the-ai-models.md) · [All parts](../README.md#the-guide) · [Next part →](09-ai-on-every-device.md)
