---
layout: post
title: "Curiosity Corner: A Private AI for My Kids on a Raspberry Pi"
subtitle: "No cloud. No accounts. No questions leaving the house. The answers are ours."
author: Ian D. Hanley
date: 2026-11-27
categories: [AI, Self-Hosting, Raspberry Pi]
tags: [Raspberry Pi, Ollama, Qwen3, Local AI, SLM, Self-Hosting, Privacy, DevSecOps, Edge AI]
keywords: Microsoft, Sentinel, Defender, Azure, Cloud, Cyber, Security, DevSecOps, KQL, XDR, MXDR, SIEM, Ollama, Raspberry Pi, Qwen3, Local LLM
excerpt: "A few months ago I put Qwen3 on a Raspberry Pi and argued the machine was mine. Then my daughters started asking it questions. Here's how the little AI box became Curiosity Corner."
---

My 4-year-old and my 6-year-old ask approximately nine hundred questions a day. Why is the sky blue. Where do clouds go. Do fish sleep. Is a tomato a fruit or a vegetable (don't).

A few months back I'd put a quantized Qwen3 model on a Raspberry Pi 4B, benchmarked it on Ollama, and come away convinced the little box was genuinely *mine* — no API key, no monthly bill, no off switch that belonged to someone else. It sat on a shelf being quietly impressive and doing nothing in particular. Then it collided with the nine hundred questions.

The path of least resistance for all that curiosity is a smart speaker or a chatbot app. And every time I reached for one, the detection engineer in me flinched. Those questions — what a small child is curious about, in her own words, in her own voice — are about as intimate a telemetry stream as exists. I spend my working life thinking about where data goes and who gets to keep it. I was not about to pipe my kids' curiosity into someone's ad-targeting graph in exchange for a convenient answer.

So I pointed the Pi at the problem. The brain was already there and already private; it just needed a face.

Getting Ollama and Qwen3 onto the Pi in the first place is its own write-up — [I covered that part here](https://www.hanley.cloud/2026-08-17-AI-Sovereignty-on-a-Raspberry-Pi/) — so this one starts from a Pi that already answers on port `11434`, and builds everything the kids actually touch.

So I built **Curiosity Corner**: a kid-friendly front end for the Pi, with big buttons, a cheerful voice, and answers tuned to the age of whoever's asking. No cloud. No accounts. Nothing leaves the house.

![Curiosity Corner welcome screen]({{ site.baseurl }}/assets/img/curiosity-corner/welcome.png)

---

## One File, No Framework

The whole front end is a single `curiosity-corner.html` file. No React, no build step, no `node_modules` folder quietly eating your SD card. One file you can `scp` to the Pi and serve with Python's built-in web server.

That's a deliberate choice, not laziness. On a device whose entire job is to be simple and durable, a single static file is the most boring possible thing — and boring is exactly what you want from infrastructure your kids depend on. Nothing to update, nothing to break, nothing with a supply chain.

To serve it, I'm literally just using the standard library:

```bash
python3 -m http.server 8080 --directory /home/ian
```

Then from any tablet on the home network:

```
http://brain.local:8080/curiosity-corner.html
```

The HTML talks to Ollama's `/api/chat` endpoint over the LAN and streams the response token-by-token into a chat bubble. The only state lives in the browser. Close the tab and it's gone. There's no database, no logging, no history written to disk anywhere on the Pi. I didn't have to build privacy in — I had to not build surveillance in, which is a much easier job.

### Letting the tablet reach the brain

One gotcha from the first article that bites everyone here too: by default, Ollama only listens on `localhost`. That's fine when you're `ssh`'d into the Pi, but the tablet in the living room is a different machine, and `localhost` on the tablet means *the tablet*. You have to tell Ollama to listen on the network and to accept cross-origin requests from the page:

```bash
sudo systemctl edit ollama
```

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_ORIGINS=*"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

`OLLAMA_ORIGINS=*` is comfortable *only* because this never touches the internet. It lives on an isolated segment of my home network, same as the last article's advice. Don't put `11434` on the public internet. I meant it the first time too.

---

## "Instruct" Means Instruct

Here's the first wall I walked into, and it's worth calling out because it cost me an embarrassing amount of time.

I pulled `qwen3:4b-instruct` specifically because the instruct variant skips the `<think>` phase — it answers directly instead of narrating a chain of reasoning first. For a kid waiting on a talking computer, that reasoning phase is dead air. Perfect.

Then I wanted the younger tiers to be snappier, so I reached for the smaller `qwen3:1.7b`. Dropped it in, asked it why the sky is blue, and watched the spinner churn for what felt like a geological age.

The problem is in the model tags themselves:

```bash
ian@brain:~ $ ollama list
NAME                 ID              SIZE      MODIFIED
qwen3:4b-instruct    0edcdef34593    2.5 GB    2 hours ago
qwen3:1.7b           8f68893c685c    1.4 GB    3 days ago
qwen3:8b             500a1f067a9f    5.2 GB    30 hours ago
```

See it? `4b-instruct` is the non-thinking variant. `1.7b` is **not** — there's no `1.7b-instruct` to pull. The small model I grabbed for speed was burning its entire time budget on hidden reasoning tokens before it said a single word out loud.

The fix is a single flag in the API body. Ollama lets you force thinking off per-request:

```javascript
body: JSON.stringify({
  model: t.model,
  messages,
  stream: true,
  think: false,          // kills the reasoning phase on thinking models
  keep_alive: '30m',
  options: {
    num_predict: t.num_predict,
    num_ctx: t.num_ctx,
    temperature: 0.7,
  },
}),
```

`think: false` is a no-op on `4b-instruct` (it doesn't think anyway) and a night-and-day difference on `1.7b`. One line. The lesson, as usual: read the model card, not the model name.

---

## Four Models, Four Kids-In-One

My two daughters are two years apart, which doesn't sound like much until you watch them ask questions. The 6-year-old wants *because* and *how*. The 4-year-old wants one sentence and a happy noise. A single answer can't serve both.

So Curiosity Corner has an age selector across the top — four tiers — and switching it changes **everything** behind the question: which model runs, how long the answer can be, how much vocabulary it reaches for, and how much conversation history it carries.

The tier boundaries aren't arbitrary. They're loosely mapped to how kids actually develop — Piaget's stages, if you want the textbook name:

- **Ages 3–5 (preoperational):** concrete, literal, tiny vocabulary, short attention. One or two sentences, compared to things in the room.
- **Ages 6–8 (early concrete operational):** starting to grasp cause-and-effect and *why*. A little more room.
- **Ages 9–11 (concrete operational):** categories, sequences, real scientific reasoning. Can handle a defined technical term.
- **Ages 12+ (formal operational):** abstraction, analogy, multiple perspectives. Paragraphs are fine.

And here's the move that made the whole thing feel fast: the younger two tiers run the **1.7B** model, the older two run **4B-instruct**. A 4-year-old's "why is the sky blue" does not need a 4-billion-parameter model — the 1.7B answers it just as well and roughly twice as fast. Spend the compute where the complexity actually is.

The entire tier system is a single config object in the HTML:

```javascript
const TIERS = {
  preschool: {
    model: 'qwen3:1.7b',
    prompt: `1–2 simple sentences for a 4-year-old. Warm tone. End with one emoji.`,
    num_predict: 100,
    num_ctx: 1024,
    history_limit: 6,
    // ...suggested questions
  },
  early: {
    model: 'qwen3:1.7b',
    prompt: `2–3 sentences for a 7-year-old. Simple cause-and-effect OK. End with one emoji.`,
    num_predict: 180,
    num_ctx: 1024,
    history_limit: 8,
  },
  upper: {
    model: 'qwen3:4b-instruct',
    prompt: `3–5 sentences for a 10-year-old. Define technical terms inline. End with one emoji.`,
    num_predict: 300,
    num_ctx: 2048,
    history_limit: 14,
  },
  middle: {
    model: 'qwen3:4b-instruct',
    prompt: `Full paragraph for a 13-year-old. Use proper terminology in context. Encourage deeper thinking.`,
    num_predict: 450,
    num_ctx: 2048,
    history_limit: 20,
  },
};
```

Here's the full tier matrix:

| Tier | Model | Context | Max tokens | History |
|---|---|---|---|---|
| 🌱 Ages 3–5 | qwen3:1.7b | 1024 | 100 | 3 exchanges |
| 🌿 Ages 6–8 | qwen3:1.7b | 1024 | 180 | 4 exchanges |
| 🌳 Ages 9–11 | qwen3:4b-instruct | 2048 | 300 | 7 exchanges |
| 🚀 Ages 12+ | qwen3:4b-instruct | 2048 | 450 | 10 exchanges |

There's a quiet bonus to building it this way: the tiers are a runway, not a snapshot. My daughters climb it as they grow — and the 9-month-old asleep down the hall already has a lane waiting at the bottom. The device I built for a 4- and 6-year-old will serve all three with no rework; it just advances them up the ladder as they go.

Notice the system prompts are *tiny*. An earlier draft had ten-line prompts full of polite instructions. On a Pi, every token in that system prompt is a token the CPU has to chew through on **every single request** before it generates a word. Cutting them to a single line each roughly halved the prompt-eval work per question. The model doesn't need a lecture; it needs a lane.

![Age tier selector with four options]({{ site.baseurl }}/assets/img/curiosity-corner/age-tiers.png)

---

## Making It Fast Enough for a 4-Year-Old

A 4-year-old's patience is measured in low single-digit seconds. This was the real engineering problem — not accuracy, *latency*. Here's every lever I pulled, roughly in order of impact.

### "Thinking" isn't the only thing that feels like thinking

Before the first token appears, Ollama has to process your entire prompt — the system prompt plus any conversation history — through the model. That's **prompt evaluation**, and on an ARM CPU it's slow and completely invisible. The spinner looks identical whether the model is "thinking" or just reading your question. Half my early "why is it so slow" confusion was prompt eval masquerading as reasoning.

Shorter prompts (above) and shorter history (`history_limit`) both attack this directly.

### Keep the model warm

By default Ollama unloads a model from RAM after five minutes idle. On a Pi reading from an SD card, reloading 2.5 GB of weights is brutal — easily the worst-case delay in the whole system. Setting `keep_alive: '30m'` on every request keeps the active model resident for half an hour, so the model stays hot as long as *somebody* asks a question every so often.

### Pre-warm on tier select, not on first question

This one's my favorite little trick. The model doesn't start loading until the first request arrives — which means the very first question of the day always paid the load tax. But we know which model a tier needs *the instant the tier is selected*, before anyone types anything. So I fire a throwaway request the moment a tier pill is tapped:

```javascript
function warmModel() {
  const t = tier();
  fetch(`${config.apiUrl}/api/generate`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ model: t.model, keep_alive: '30m' }),
  }).catch(() => {}); // fire and forget
}
```

It runs on page load and on every tier switch. By the time a kid finishes tapping a suggestion chip, the model is already loaded and waiting. Pre-emption beats optimization.

### Pin the CPU to full speed

The Pi defaults to the `ondemand` governor, which throttles the clock down when it thinks the CPU is idle — and then has to spin back up when a request lands, adding latency to exactly the moment you care about. Force `performance`:

```bash
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

On Raspberry Pi OS Trixie the old `cpufrequtils` package is gone, so to make it stick across reboots I wrote a tiny one-shot service (more on the systemd pattern below).

### Overclock (with a heatsink, please)

Inference is purely CPU-bound, so clock speed converts directly into tokens per second. The Pi 4B is comfortable at 2.0 GHz with real cooling. In `/boot/firmware/config.txt`:

```ini
# Overclock
over_voltage=6
arm_freq=2000
gpu_freq=750
```

```bash
ian@brain:~ $ vcgencmd measure_clock arm
frequency(48)=2000478464
```

Ten to fifteen percent, free. **Do not do this without a heatsink and fan** — a throttling Pi is slower than a stock one, and you'll have chased the gain right back out the thermal exhaust.

### Flash attention and thread count

Two more Ollama environment flags, alongside the networking ones from earlier:

```ini
Environment="OLLAMA_NUM_THREADS=4"
Environment="OLLAMA_FLASH_ATTENTION=1"
```

Four threads for four cores; flash attention trims the memory bandwidth cost of the attention step.

Here's the whole optimization story in one table. These are **levers and their qualitative effect**, not a benchmark — your mileage depends on cooling, storage, and which tier you're on:

| Lever | What it actually does | Felt impact |
|---|---|---|
| `think: false` | Stops the 1.7B from generating hidden reasoning | Huge (younger tiers) |
| Pre-warm on select | Pays the model-load tax before the question | Huge (first question) |
| `keep_alive: 30m` | Keeps weights resident in RAM | Large (steady use) |
| `performance` governor | No clock spin-up delay per request | Medium |
| 2.0 GHz overclock | More tokens/sec, CPU-bound | ~10–15% |
| Trimmed system prompts | Fewer tokens to prompt-eval per request | Medium |
| 1.7B for younger tiers | Half the parameters to run | Large (those tiers) |
| Flash attention + threads | Cheaper attention, full core use | Small–medium |

Stack them all and the little ones get their answer in a beat or two. Which, for this audience, is the entire ballgame.

---

## It Has to Just Be There

Infrastructure my kids use has a hard requirement: it survives a reboot and comes back on its own. Nobody is going to `ssh` in to start a web server because the power blinked. If it isn't automatic, it doesn't exist.

Ollama's installer already registers a systemd service, so that half is handled. The web server and the tuning each got their own unit.

**The web server:**

```ini
# /etc/systemd/system/curiosity-corner.service
[Unit]
Description=Curiosity Corner Web Server
After=network.target

[Service]
Type=simple
User=ian
WorkingDirectory=/home/ian
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /home/ian
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**The CPU governor**, since Trixie dropped `cpufrequtils`:

```ini
# /etc/systemd/system/cpu-performance.service
[Unit]
Description=Set CPU governor to performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

**And the warm-up**, so even the first question after a cold boot is fast — this one loads the default model into RAM five seconds after Ollama is up:

```ini
# /etc/systemd/system/ollama-warmup.service
[Unit]
Description=Pre-warm Ollama model
After=ollama.service
Requires=ollama.service

[Service]
Type=oneshot
ExecStartPre=/bin/sleep 5
ExecStart=/usr/bin/curl -s http://localhost:11434/api/generate -d '{"model":"qwen3:1.7b","keep_alive":"60m"}'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now curiosity-corner cpu-performance ollama-warmup
```

Now a cold boot comes up fully armed. After a reboot, the proof is all green:

```bash
ian@brain:~ $ curl -s http://localhost:11434/api/ps | python3 -m json.tool
{
    "models": [
        {
            "name": "qwen3:1.7b",
            "size": 1882424605,
            "details": { "parameter_size": "2.0B", "quantization_level": "Q4_K_M" },
            "expires_at": "2026-08-21T21:42:09-04:00"
            // [...]
        }
    ]
}
```

The model is already sitting in RAM before anyone opens a browser. That's the whole point.

---

## "Can They Break It?"

The question every parent-engineer asks: what happens when both kids hammer it at once?

Two different things are being served, and they behave differently. The **web server** is handing out one static file — a hundred tabs could request it and the Pi wouldn't notice; there's nothing to compute. **Ollama** processes inference **sequentially** by default. If both girls fire a question within a few seconds of each other, Ollama finishes the first completely, then immediately starts the second. The second kid just watches the dots a little longer. It queues; it does not crash.

You *can* set `OLLAMA_NUM_PARALLEL` to run requests concurrently — and on a Pi 4 you absolutely should not. Two inference streams on the same model halves the speed of both and puts real pressure on 8 GB of RAM. Sequential queuing is the correct behavior here, not a limitation to engineer around. For two kids taking turns, it's a non-issue. The realistic ceiling is three or four casual users before the wait times get annoying — and even then it degrades into *slow*, never *down*.

And because every browser session keeps its own state in its own tab, there's nothing shared to corrupt and nothing on the Pi to clean up. No cron job to clear a cache. No scheduled reboot to stay healthy. The model is stateless; nothing accumulates between questions. It just sits there, boring and ready.

---

## The Voice — and the One Honest Caveat

Half the magic for a pre-reader is that it talks back. Curiosity Corner reads every answer aloud, and it does it entirely on-device using the browser's built-in `SpeechSynthesis` API. No cloud TTS, no streaming audio off the Pi — the text-to-speech runs in the browser on the tablet itself. On an iPad the system voices are genuinely good.

The microphone button is where I owe you the one honest asterisk in this whole build. Browser **speech-to-text** (`SpeechRecognition`) is *not* guaranteed local. In Chrome and Chromium it ships the captured audio to Google's servers to transcribe. For a project whose entire thesis is "nothing leaves the house," that's a real contradiction, and I'm not going to paper over it.

So I made it a deliberate choice, surfaced right in the UI:

> 🔒 All questions go only to the Ollama model on your local network. Voice input (microphone) may use your browser's cloud speech service — toggle it off or use the keyboard for full privacy.

The keyboard and the tappable suggestion chips are fully private and always will be. The mic is a convenience with a cloud dependency, clearly labeled, off if you want it off. The genuinely sovereign fix is to run Whisper.cpp or Vosk as a local speech endpoint on the Pi — a whole separate project given the 4B's constraints, and one I'll likely write up on its own.

Naming the leak is the security-practitioner move. The worst privacy story is the one that pretends it's airtight.

---

## Self-Hosting Changes the Control Plane — For Them, Too

I've made this argument before about myself. It lands harder when it's about my kids.

When a child asks a cloud assistant a question, that question becomes someone else's data. It gets logged, associated, retained under a policy you didn't write and can't see, used to train models you'll never audit. We've normalized this so thoroughly that *not* doing it reads as paranoia. A July 2026 reminder — when Hugging Face got hit and a pile of tokens and private model data walked out the door — is just the version of that story that made the news. The quieter version runs every day, and the data is kids' curiosity.

Curiosity Corner doesn't log. It can't, structurally — there's nowhere for a log to go. The conversation lives in a browser tab and evaporates when the tab closes. The model weights sit on an SD card in my house. The answers are generated by a CPU I overclocked myself. If I unplug it, it's gone, and no retention policy anywhere disagrees.

That's not a smaller version of the cloud experience. It's a different control plane. The same one the first article was about — just pointed at the people I most want it pointed at.

---

## Your Kids' AI Doesn't Have to Be Huge to Be Theirs

Let me be clear-eyed about what this is. A 1.7B/4B quantized model on a $75 computer. It is not going to tutor anyone through calculus. It occasionally gets things charmingly wrong. It is slower than the thing in your pocket.

It is also **ours**, in a way nothing in my pocket is.

```
The model isn't enormous.
The hardware isn't impressive.
The latency isn't zero.

But the questions are theirs.
And so are the answers.
```

My daughters don't know what a control plane is. They know the little box on the shelf answers their questions in a friendly voice, and that it's *theirs*. Their baby brother doesn't know anything yet — but the bottom tier is already there, holding a place for his first *why*. One day all three will understand the rest of it — that somebody chose to keep their curiosity at home instead of renting it out.

That's a feature no benchmark measures.

---

### Want to go deeper?

If you liked the self-hosting and detection-engineering mindset in this one, the [KQL Detection of the Week](https://www.devsecopsdadattack.com/) series and my Microsoft security books (*PowerShell Toolbox*, *KQL Toolbox*, *Ultimate Microsoft XDR*) are where I spend most of my words.

### Helpful Links, References, & Resources

- [AI Sovereignty on a Raspberry Pi: Running Qwen3 with Ollama](https://www.hanley.cloud/2026-08-17-AI-Sovereignty-on-a-Raspberry-Pi/) — the Pi build and benchmarks this one stands on
- [Ollama](https://ollama.com/) — the local inference runtime
- [Qwen3 model family](https://ollama.com/library/qwen3) on Ollama
- [Ollama API reference](https://github.com/ollama/ollama/blob/main/docs/api.md) — `keep_alive`, `think`, and `options`
- [MDN: Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) — `SpeechSynthesis` and `SpeechRecognition`
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp) / [Vosk](https://alphacephei.com/vosk/) — for a future fully-local voice endpoint
- WireGuard — still the right way to reach any of this remotely
