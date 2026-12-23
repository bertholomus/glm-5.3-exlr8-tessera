# GLM-5.3 recipes for Tessera

<!-- banner:start -->
<!-- banner:end -->

Tested settings for running GLM-5.3 with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
<!-- speeds:end -->

## Run a recipe

The table shows the oldest tesserax each recipe works with. To install 0.8.20:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights and can take hours.

<!-- recipes:start -->
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `glm-5.3` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "glm-5.3", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
<!-- quality:end -->

<!-- weights:start -->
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
