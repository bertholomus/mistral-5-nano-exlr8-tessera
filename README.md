# Mistral-5-Nano recipes for Tessera

<!-- banner:start -->
![Mistral 5 Nano recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Mistral 5 Nano with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 8<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| Mac&nbsp;Studio, 256&nbsp;GB | [Mistral 5 Nano k2](#mac-studio-256-gb-mistral-5-nano-k2) | **157.6** | **382.8** | **4,499** | 1M | 4,194,304&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights.

<!-- recipes:start -->
### Mac Studio, 256 GB: Mistral 5 Nano k2

[![Mistral 5 Nano k2 on Mac Studio, 256 GB: 157.6 tok/s for one session, 382.8 tok/s in total for 8 sessions, 4,499 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/mistral-5-nano-exlr8-tessera#0e6111e122ac31644a45c117488d1718e5f483d9 serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 40 minutes: 711 requests finished with no errors. In a second test with the KV memory at its full 4,194,304 tokens, at least 72% of memory (184 GiB) stayed free.

**[Recipe and full results](mac-studio-256gb/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `mistral-5-nano` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistral-5-nano", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. The first row is our own run with this repo's recipe, with thinking on. The second is Kindling AI's run from the public leaderboard: the same model with 4-bit experts instead of 2-bit, on tesserax 0.8.17 with other sampling settings. The two passed 57 and 56 of 72 tries, so this test shows no loss from the smaller weights.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/mistral5-nano/)

| Weights | EXLR8 k2 |
| --- | --- |
| Used on | Mac Studio |
| Bits per weight | 2.68 |
| Loaded size | 30 GiB |
| **Fidelity** | **93.6%** |
| in code | 96.2% |
| in agent work | 85.3% |
| in long text | 94.5% |
| in reasoning | 97.8% |
| in prose | 94.2% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. k2 means 2 bits per expert weight.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/mistral-5-nano-95b-exlr8](https://huggingface.co/kindlingai/mistral-5-nano-95b-exlr8/tree/413fc8f7e2d50b6a7f0bf452a5687b2116e28690)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are MIT. The model weights use the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/kindlingai/mistral-5-nano-95b-exlr8/blob/413fc8f7e2d50b6a7f0bf452a5687b2116e28690/LICENSE.md).
