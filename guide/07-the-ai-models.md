# Part 7: The AI Models

*Everything is running. From here you only add models and use them.*

## Step 21 · Download three models

**Where:** Server (M5) · **Time:** about 20 to 60 min

Each model has one job. Download all three at once, one Terminal tab each.

| Model | Job | Why this one | Size |
|---|---|---|---|
| Qwen4-35B-A3B-4bit | Everyday: questions, writing, ideas | Qwen's newest everyday model, fast and smart enough for daily use. Speed: [to be measured]. | 32.2 GB |
| Qwen3.8-27B-4bit | The thinker: coding, homework steps, hard problems | Uses all 27B on every word, so it's slower (about 50 tok/s) and more careful. | 16.1 GB |
| Qwen3-4B-Instruct-2507-4bit | The helper: chat titles, tags, search queries | Does the background jobs, so the big models stay free for the family. | 2.3 GB |

💻 **Tab 1: the everyday model**

```bash
hf download mlx-community/Qwen4-35B-A3B-4bit --local-dir ~/ai/models/mlx-community/Qwen4-35B-A3B-4bit
```

You'll see: A progress bar.

💻 **⌘T for a new tab. Tab 2: the thinker**

```bash
hf download mlx-community/Qwen3.8-27B-4bit --local-dir ~/ai/models/mlx-community/Qwen3.8-27B-4bit
```

You'll see: A second progress bar.

💻 **⌘T. Tab 3: the helper**

```bash
hf download mlx-community/Qwen3-4B-Instruct-2507-4bit --local-dir ~/ai/models/mlx-community/Qwen3-4B-Instruct-2507-4bit
```

You'll see: A third progress bar.

💻 **When all three finish, check the sizes**

```bash
du -sh ~/ai/models/mlx-community/*
```

You'll see: One line per model, about the sizes in the table.

<details>
<summary>Explain step 21</summary>

**In plain words**

Each model is a folder of files. One tab per model keeps each progress bar clean. It isn't much faster overall: your internet line is usually the limit, and hf already downloads several files at once.

**Each part**

- `hf download mlx-community/… --local-dir …`: Downloads one model from Hugging Face into its own folder in ~/ai/models/mlx-community, where oMLX finds it.

- `du -sh ~/ai/models/mlx-community/*`: Shows how much space each model takes.

**Who is mlx-community?**

A group on Hugging Face that converts models to Apple's MLX format. The originals come from Qwen.

**Official links**

- [Qwen on Hugging Face](https://huggingface.co/Qwen)
- [MLX Community models](https://huggingface.co/mlx-community)
- [Hugging Face: the hf command](https://huggingface.co/docs/huggingface_hub/guides/cli)

</details>

---

## Step 22 · Load and pin the models

**Where:** M5 · browser · **Time:** about 5 min

Keep the everyday model and the helper loaded all the time, so the family never waits. The thinker loads when someone needs it.

🖱️ oMLX dashboard (Dock icon from step 15) → **Settings** → **Model Settings**

You'll see: **Available Models**, with all three listed.

🖱️ 35B and 4B: click **Load** under Status, then the pin under **Pin**

You'll see: Status says **Loaded**, and the pin is on.

🖱️ 27B: leave unpinned. Click its ⚙ (Sampling Settings) → **TTL (Seconds)**: `600` → **Save**

You'll see: It loads on the first question and unloads after 10 quiet minutes.

<details>
<summary>Explain step 22</summary>

**In plain words**

Loading a model moves it into memory, which takes a few seconds. Pinned models stay loaded, so answers start right away. The idle timeout unloads the 27B when nobody's used it for a while, so its memory is free for other things.

**Official links**

- [oMLX on GitHub](https://github.com/jundot/omlx)

</details>

---

## Step 23 · Connect oMLX, then first chat

**Where:** M5 · browser · **Time:** about 10 min

Now that the models are in oMLX, connect Open WebUI to it with the openwebui sub-key. Then talk to each model once, and give the helper its job.

🖱️ Open `http://127.0.0.1:8080`, sign in → your name (bottom left) → **Admin Panel** → Settings → **Connections**

*Where: M5 · browser*

⌨️ OpenAI API → **+**: URL `http://127.0.0.1:8000/v1`, Auth **Bearer**, the **openwebui sub-key**

*Where: M5 · browser*

You'll see: Not the main key.

> ⚠️ **8000 or 8080?** 8000 is oMLX (the models), 8080 is Open WebUI (this page). The connection always points to 8000 and ends in `/v1`.

🖱️ Click **↻** next to the URL, then **Save**

*Where: M5 · browser*

You'll see: A green “verified”.

🖱️ Switch off `api.openai.com` and the whole **Ollama API** section, then **Save** at the bottom

*Where: M5 · browser*

You'll see: Only the 8000 connection is on.

🖱️ Reload Open WebUI (⌘R) → **New Chat** → model menu

You'll see: All three models in the list. This is the proof that Open WebUI is talking to oMLX.

> ⚠️ **No models?** Check the connection URL above: `http://127.0.0.1:8000/v1`.

⌨️ **Pick the 35B and ask: *What's the capital of Australia, and why isn't it Sydney? Two sentences.***

You'll see: A two-sentence answer.

> ⚠️ **“Cannot apply chat template to empty conversation”?** Reload the page and send again.

🖱️ **Try the 27B and the 4B with the same question**

🖱️ Admin Panel → Settings → Interface → **Task Model** → Qwen3-4B

You'll see: The helper now writes chat titles, tags and search queries.

The five test prompts

```bash
1. Quick:     What's the capital of Australia, and why isn't it Sydney? Two sentences.
2. Homework:  Explain photosynthesis to a 10-year-old in under 100 words.
3. Documents: Summarise this in 3 bullet points: [paste the full text of any article]
4. Coding:    Write a Python function that removes duplicates from a list but keeps the order. Add one test.
5. Reasoning: A bat and a ball cost $1.10. The bat costs $1.00 more than the ball. How much is the ball? Explain.
```

<details>
<summary>Explain step 23</summary>

**In plain words**

Open WebUI is only the chat page. It talks to oMLX (door 8000) to get answers, and the openwebui sub-key is what lets it in.

**Why did ↻ say “verified”?**

It checks that something answered at that address. The real proof is the next row, when the models appear in New Chat.

**The task model**

The task model does Open WebUI's small background jobs. Giving them to the 4B keeps the big models free to answer the family.

**Official links**

- [Open WebUI docs](https://docs.openwebui.com)

</details>

---

## Step 24 · Family accounts and model access

**Where:** M5 · browser · **Time:** about 5 min

One account per person keeps everyone's chats private.

🖱️ Admin Panel → **Users** → **+**, one per person

🖱️ Admin Panel → Settings → **Models** → each model → access → give the family **Read** confirm label

🖱️ **Log in as a family member in a private window and send one message**

You'll see: An answer.

> ⚠️ **“Model Not Found”?** That account has no Read access to the model.

<details>
<summary>Explain step 24</summary>

**In plain words**

A new account sees no models until you give it access. That's on purpose, so you choose who uses what.

**Official links**

- [Open WebUI docs](https://docs.openwebui.com)

</details>

---

## Step 25 · Web search (optional)

**Where:** M5 · browser · **Time:** about 2 min

Let the models look things up online when you ask them to.

🖱️ Admin Panel → Settings → **Web Search** → on → engine **DDGS** → **Save**

You'll see: DDGS needs no key.

🖱️ **In a chat, turn on web search and ask something recent**

You'll see: The answer lists its sources.

> ⚠️ **Analysing a whole article?** Web search gives the model only pieces. Turn it off and paste the full text.

<details>
<summary>Explain step 25</summary>

**In plain words**

DDGS is a free search tool that asks several search engines at once. The search happens on the internet; the thinking still happens on your Mac.

**Official links**

- [DDGS search library](https://github.com/deedy5/ddgs)
- [Open WebUI docs](https://docs.openwebui.com)

</details>

---

[← Previous part](06-pull-the-plug.md) · [All parts](../README.md#the-guide) · [Next part →](08-tailscale-ai-anywhere.md)
