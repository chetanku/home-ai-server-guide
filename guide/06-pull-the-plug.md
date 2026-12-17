# Part 6: Pull the plug

*The only real proof that both start by themselves. Do it before any models, so a failure has one cause.*

## Step 20 · Restart and watch both come back

**Where:** Server (M5) · **Time:** about 5 min · **needs your Mac password**

> **ⓘ OPTIONAL** On your everyday Mac: **optional.** It proves the server comes back after a restart. Skip it if you skipped steps 16 and 19.

Restart the server and don't touch anything. Both apps should come back on their own.

💻 **Restart the server**

```bash
sudo shutdown -r now
```

You'll see: The Mac restarts and logs in by itself.

⏳ **Wait 2 to 3 minutes. Don't click anything**

🖱️ oMLX dashboard (Dock icon) → **Dashboard**

You'll see: Running

> ⚠️ **oMLX didn't open?** Check step 16's Open at Login list.

🖱️ **Open `http://127.0.0.1:8080`**

*Where: M5 · browser*

You'll see: Still logged in, and the page loads.

> ⚠️ **Page won't load?** Look at `~/Library/Logs/openwebui.log`.

<details>
<summary>Explain step 20</summary>

**In plain words**

This is what will happen after every power cut or update: the Mac starts, logs in by itself, and both apps start without anyone touching it.

**Each part**

- `sudo shutdown -r now`: Restarts the Mac right away.

</details>

---

[← Previous part](05-chat-ai-open-webui.md) · [All parts](../README.md#the-guide) · [Next part →](07-the-ai-models.md)
