# Part 9: AI on every device

*Every other device is just a client: Tailscale plus the link.*

## Step 29 · Second Mac and laptop

**Where:** Second Mac · **Time:** about 5 min

Install Tailscale, open the link, and keep it as an app.

🖱️ **Install Tailscale, allow the VPN and extension, sign in to the same account**

🖱️ **Open the link. Chrome: install icon in the address bar**

You'll see: Or ⋮ → Cast, save, and share → **Install page as app**.

💻 **Check the line to the server**

```bash
tailscale ping tcm-ai
```

You'll see: pong … via … direct

`via DERP` also works: it's a relay, a bit slower.

💻 **Manage the server from anywhere**

```bash
ssh YOUR_USER@tcm-ai
```

You'll see: The same ssh as step 07, now from anywhere. Nothing is opened to the internet.

<details>
<summary>Explain step 29</summary>

**In plain words**

Every device that should reach the server needs Tailscale signed in to the same account.

**Each part**

- `tailscale ping tcm-ai`: Checks the private line to the server, and whether it's direct or through a relay.

- `ssh YOUR_USER@tcm-ai`: Opens a Terminal on the server over Tailscale. Port 22 is never opened on your router.

**Official links**

- [Tailscale downloads](https://tailscale.com/download)

</details>

---

## Step 30 · Phones

**Where:** Phone · **Time:** about 5 min

Tailscale on the phone, then the chat page on the home screen.

🖱️ **Install Tailscale from the App Store or Play Store, sign in, turn it on**

🖱️ Check **VPN On Demand** is on

You'll see: It's on by default on iPhone.

🖱️ **Open the link, sign in, add to the home screen**

You'll see: iPhone: Share → **Add to Home Screen**. Android: ⋮ → **Add to Home screen**.

<details>
<summary>Explain step 30</summary>

**In plain words**

Closing the Tailscale app is fine. What turns it off: the in-app switch, Settings → VPN, or another VPN app.

**Family support line**

“Can't connect? Check Tailscale is on.”

**Official links**

- [Tailscale downloads](https://tailscale.com/download)

</details>

---

## Step 31 · Prove it from a phone

**Where:** Server (M5), Phone · **Time:** about 5 min · **needs your Mac password**

The real test of “from anywhere”: the server restarts by itself and a phone away from home still gets in.

💻 **Restart the server and don't touch it**

```bash
sudo shutdown -r now
```

🖱️ **Phone: Wi-Fi off, Tailscale on, open the link**

*Where: Phone*

You'll see: tcm-ai **green** in the Tailscale app, and the chat answers.

<details>
<summary>Explain step 31</summary>

**In plain words**

Turning Wi-Fi off makes the phone use mobile data, like it would away from home.

</details>

---

[← Previous part](08-tailscale-ai-anywhere.md) · [All parts](../README.md#the-guide) · [Next part →](10-how-fast-is-our-ai.md)
