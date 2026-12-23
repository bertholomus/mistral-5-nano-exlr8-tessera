# Mistral-5-Nano recipes for Tessera

Recipes by Bertholomus AI for running Mistral 5 Nano (95B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| Mac Studio, 256 GB | [Mistral 5 Nano k2](#mac-studio-256-gb-mistral-5-nano-k2) | **157.6** | **382.8** (8 sessions) | **4,499** (32K) | 1M | 4,194,304 fp8 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware below. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
### Mac Studio, 256 GB: Mistral 5 Nano k2

[![Mistral 5 Nano k2 on Mac Studio, 256 GB: 157.6 tok/s for one session, 382.8 tok/s in total for 8 sessions, 4,499 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
tesserax --recipe git+https://github.com/bertholomus/mistral-5-nano-exlr8-tessera#0e6111e122ac31644a45c117488d1718e5f483d9 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 40 minutes: 711 requests finished with no errors. In a second test with the KV memory at its full 4,194,304 tokens, at least 72% of memory (184 GiB) stayed free.

**[Recipe and full results](mac-studio-256gb/)**
<!-- recipes:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- The engine: [kindlingai/tessera](https://github.com/kindlingai/tessera)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/mistral-5-nano-95b-exlr8](https://huggingface.co/kindlingai/mistral-5-nano-95b-exlr8/tree/413fc8f7e2d50b6a7f0bf452a5687b2116e28690)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are MIT. The model weights use the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/kindlingai/mistral-5-nano-95b-exlr8/blob/413fc8f7e2d50b6a7f0bf452a5687b2116e28690/LICENSE.md).
