# Mistral-5-Nano recipes for Tessera

Recipes by Bertholomus AI for running Mistral 5 Nano (95B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
| Hardware | Recipe | KV tokens | Sessions | Needs tesserax |
|---|---|---|---|---|
| Mac Studio, 256 GB | [Mistral 5 Nano k2](mac-studio-256gb/) | 4,194,304 fp8 | 8 | 0.8.20 or newer |

**Mac Studio, 256 GB: Mistral 5 Nano k2**

```bash
tesserax --recipe git+https://github.com/bertholomus/mistral-5-nano-exlr8-tessera#0e6111e122ac31644a45c117488d1718e5f483d9 serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 40 minutes: 711 requests finished with no errors. In a second test with the KV memory at its full 4,194,304 tokens, at least 72% of memory (184 GiB) stayed free.
<!-- recipes:end -->

## More

- Weights: [kindlingai/mistral-5-nano-95b-exlr8](https://huggingface.co/kindlingai/mistral-5-nano-95b-exlr8/tree/413fc8f7e2d50b6a7f0bf452a5687b2116e28690)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are MIT. The model weights use the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/kindlingai/mistral-5-nano-95b-exlr8/blob/413fc8f7e2d50b6a7f0bf452a5687b2116e28690/LICENSE.md).
