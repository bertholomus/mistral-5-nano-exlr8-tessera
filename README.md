# Mistral 5 Nano on a 256 GB Mac Studio

Runs Mistral 5 Nano k2 with 16,777,216 tokens of BF16 KV shared by up to 16 sessions, up to 1M tokens of context per session, and MTP auto speculative decoding. Text only (no vision tower).

## Run it

You need a Mac Studio with 256 GB of memory, about 40 GB of free disk, and tesserax 0.8.25 or newer.

The main [README](https://github.com/bertholomus/mistral-5-nano-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.20, 2026-12-23, low reasoning effort (`--effort low`). Measured after the 40-minute load test below.

| Test | Result |
|---|---|
| One session, code | 157.6 tok/s |
| One session, prose | 147.9 tok/s |
| One session, structured output | 198.6 tok/s |
| 2 / 4 / 8 sessions, total | 219.2 / 305.8 / 382.8 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,124 / 4,499 / 4,203 tok/s |

The run passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load tests

**16M BF16 KV upgrade (2026-12-26, tesserax 0.8.25).** Switched from 4,194,304 FP8 KV across 8 slots to 16,777,216 BF16 KV across 16 slots.

- Single-session decode ran 16.1% faster than FP8 KV on the same binary (56.74 vs 48.87 tok/s in our paired check).
- A 16-slot concurrent load test finished 84 of 84 requests with no errors, 80% minimum free memory, 47.0 GiB peak RSS, and zero swap growth.
- Calibrated headroom stays 22.1 GiB under the 240 GiB Metal limit at full 16M BF16 KV allocation.

**40 minutes of mixed work (tesserax 0.8.20).** 8 sessions ran at once with short, 8K, 32K and 128K prompts (up to 159K tokens) and thinking off.

- 711 requests finished with no errors, after reading 23.0 million prompt tokens. Our check flagged one reply for repeating itself.
- The longest wait for an answer was a little over 2 minutes.
- At least 78% of memory stayed free.

**Full KV.** 8 sessions sent prompts of 664K to 685K tokens each until the server had set aside its full KV memory (4,194,304 tokens). Then mixed prompts ran for 10 more minutes.

- 83 requests finished with no errors.
- At least 72% of memory (about 184 GiB) stayed free.

## Lookups in long lists

The 40-minute test also asks the model to find one item in a long list of near-identical lines, with thinking off. It got 203 of 247 right, so about 1 in 6 answers was wrong. We did not record which list sizes the misses came from. If you need exact lookups, check the answers.

## If it gets stuck thinking

In long agent chats this model can repeat itself while it thinks, until it hits the reply limit. That stopped [RealMark](https://github.com/kindlingai/realmark) twice: once with thinking on, and once with `enable_thinking` set to false, which the model ignored. A thinking budget of 0 fixed it. Add both fields to your request:

```json
"chat_template_kwargs": {"enable_thinking": false},
"thinking_budget": 0
```

RealMark then finished with a score of 2,633.7 and grade C+ (2026-12-24, tesserax 0.8.20). It was fast, but it got many words wrong when it had to change a long text word by word. One of the 48 replies still ran to the 8,192-token limit, so set `max_tokens` too.
