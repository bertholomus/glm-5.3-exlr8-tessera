# GLM-5.3 recipes for Tessera

<!-- banner:start -->
![GLM-5.3 recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running GLM-5.3 with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 2<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 4x&nbsp;DGX&nbsp;Spark, 512&nbsp;GB | [GLM-5.3 qh322](#4x-dgx-spark-512-gb-glm-53-qh322) | **67.0** | **74.1** | **1,544** | 393,216 | 393,216&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights and can take hours.

<!-- recipes:start -->
### 4x DGX Spark, 512 GB: GLM-5.3 qh322

[![GLM-5.3 qh322 on 4x DGX Spark, 512 GB: 67.0 tok/s for one session, 74.1 tok/s in total for 2 sessions, 1,544 tok/s prefill, 393,216 tokens of context](docs/cards/dgx-spark-4x.svg)](dgx-spark-4x/)

Needs 4 tesserax processes, one per machine or GPU. See [dgx-spark-4x/README.md](dgx-spark-4x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-exlr8-tessera#d6407d04e811019a31fcdf96b24275a143b92dce`.

Tested: 2026-12-23 with tesserax 0.8.20. 3 sessions ran for 40 minutes: 183 requests finished with no errors, with prompts up to 167K tokens and at least 6.7 GiB of memory free on each Spark. It picked the wrong line in 7 of 63 long-list questions, and it often misreads pictures.

**[Recipe and full results](dgx-spark-4x/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `glm-5.3` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "glm-5.3", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1 and 2 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

![How close these weights stay to the original](docs/weights.svg)

| Weights | Used on | Size | KL divergence |
|---|---|---|---|
| **EXLR8 qh322** | 4x DGX Spark | 312 GB | 0.0316 |

The numbers come from the [model card](https://huggingface.co/kindlingai/glm-5.3-exlr8-k2-k3-k4). [QuantMark](https://github.com/kindlingai/quantmark), a benchmark for quantized weights, has not scored this model yet.

**What the name means.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. qh322 means 3.22 bits per expert weight on average, with extra tuning that adds no size.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/glm-5.3-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/glm-5.3-exlr8-k2-k3-k4)
- Drafter: [kindlingai/glm-5.3-kfly](https://huggingface.co/kindlingai/glm-5.3-kfly)
- Picture add-on: [kindlingai/glm-5.3-vision](https://huggingface.co/kindlingai/glm-5.3-vision)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are Apache-2.0. The model weights use the [GLM-5.3 license](https://huggingface.co/kindlingai/glm-5.3-exlr8-k2-k3-k4/blob/6caa70189305b68df01eab77b343823aed4e9186/LICENSE). The KFly drafter and the picture add-on are for non-commercial use only ([CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)).
