# Store 95B, compute with 7B

A Mixture-of-Experts cost and memory calculator for the two Mistral 5 models announced 17 Dec 2026. It shows the gap between what you must store (total parameters) and what each token computes (active parameters).

## What it does

Pick a model, a weight precision, and input/output token counts. The page updates live with:

- estimated weights memory in GB
- active share of parameters (with a bar)
- API cost in USD
- a sourced GPU note for the selected model

The default view is Mistral 5 Nano, 4-bit, 1,000,000 input and 1,000,000 output tokens.

## Screenshots

![Mistral 5 Nano at 4-bit: 95B total, 7B active, 47.5 GB estimated weights, $0.405 API cost for 1M input and 1M output tokens](screenshots/nano-4bit.png)

![Mistral 5 Flash at 4-bit: 422B total, 24B active, 211.0 GB estimated weights, $0.720 API cost for 2M input and 500k output tokens](screenshots/flash-4bit.png)

Demo data only: token counts are examples, model numbers and prices are from the sources below.

## How to run

Open `index.html` directly in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000/.

## Model numbers

| Model | Total params | Active params | API input / 1M tokens | API output / 1M tokens | GPU note |
|---|---|---|---|---|---|
| Mistral 5 Nano | 95B | 7B | $0.105 | $0.30 | Single NVIDIA Hopper GPU (per Mistral) |
| Mistral 5 Flash | 422B | 24B | $0.21 | $0.60 | 8x H100 / 4x H200 / 2x B200-B300 (per TechCrunch reporting) |

Sources:

- https://mistral.ai/news/mistral-5/
- https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/

## How each output is calculated

The model data is a plain `MODELS` object in `index.html`, and `compute(modelKey, bits, inputTokens, outputTokens)` is a pure function with no DOM access.

- **Weights memory (GB)** = total params x bytes per param, in decimal GB (1e9 bytes), shown to 1 decimal place. Bytes per param: 4-bit = 0.5, 8-bit = 1, 16-bit = 2. Example: Nano at 4-bit = 95 x 0.5 = 47.5 GB.
- **Active share (%)** = active params / total params x 100, shown to 1 decimal place. Nano 7.4%, Flash 5.7%.
- **API cost (USD)** = input tokens / 1e6 x input price + output tokens / 1e6 x output price. Shown with 3 decimals (5 decimals below $0.001, thousands separators and 2 decimals from $1,000). Default Nano: 1 x 0.105 + 1 x 0.30 = $0.405.
- **GPU note** is a fixed string per model, taken from the sources above.

Token inputs accept 0 to 100,000,000; the slider and number field stay in sync.

## Defaults

| Output | Value |
|---|---|
| Model | Mistral 5 Nano |
| Precision | 4-bit |
| Weights memory | 47.5 GB |
| Active share | 7.4% |
| API cost | $0.405 |

## Disclaimer

All figures are estimates. Weights memory counts model weights only and excludes KV cache and runtime overhead. API prices are as announced 17 Dec 2026 and may change.
