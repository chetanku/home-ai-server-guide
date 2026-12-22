# Part 10: How fast is our AI?

*oMLX has a speed test built in. Same settings for every model so the numbers compare.*

## Step 30 · oMLX Benchmark

**Where:** Server (M5) · **Time:** about 10 min per model

Measure how fast each model reads and writes.

| Read this | Means | 27B, plain (25 Nov) |
|---|---|---|
| TTFT | Wait before the first word | 0.8 s short · 23.5 s long article |
| TG TPS | Writing speed, one person | 54 tok/s |
| Batch 4x TG ÷ 4 | Writing speed each, four at once | 35 tok/s |
| Peak MLX | Memory used | 16 GB |

🖱️ oMLX dashboard → **Bench** → **Performance**. Model: pick it. Benchmark Context: **Novel (English)**

You'll see: Single Request Tests: tick 1024, 4096, 32768. Continuous Batching Tests: tick **2x batch** and **4x batch**. Then **Run Benchmark**.

⌨️ **Send `hi` to the model in Open WebUI first**

You'll see: So it's loaded. Don't chat while the test runs.

⏳ **Run it twice; keep the second result**

<details>
<summary>Explain step 30</summary>

**In plain words**

tok/s means tokens per second. A token is about three quarters of a word, so 54 tok/s is roughly 40 words a second.

**Official links**

- [oMLX on GitHub](https://github.com/jundot/omlx)

</details>

Race is the tool I used to compare the models. It's free: https://github.com/chetanku/race

---

[← Previous part](09-ai-on-every-device.md) · [All parts](../README.md#the-guide) · [Next part →](official-links.md)
