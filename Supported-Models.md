Every model backend rapidtools ships, with the registry key for `rapidtools.models.load()`, the default model ID, the credentials it needs and the options it accepts.

All wrappers return a `ModelOutput` from `run_inference(image_inputs, prompt)`, so pipeline code does not change when you switch providers. The registry (`PROVIDERS`, `list_providers()`, `catalog()`) is available without importing PyTorch; wrapper classes load on first use.

```python
from rapidtools.models import catalog, list_providers, load

list_providers()                 # every registry key
list_providers(kind='api')       # ['gemini', 'claude', 'openai', 'muse_spark', 'qwen']
catalog('gemini')                # curated model records for a provider, no network
model = load('gemini', api_key='AIza...', model_id='gemini-3.8-flash')
model = load('gemma4', model_id='google/gemma-4-E2B-it')
model = load('hf', model_id='Qwen/Qwen3.5-4B', load_in_4bit=True)
```

## Hosted providers (API key required)

| Provider | Key | Wrapper | Default model | Env var(s) | Catalogue |
|---|---|---|---|---|---|
| Google Gemini | `gemini` | `GeminiInference` | `gemini-3.8-flash` | `GOOGLE_API_KEY`, `GEMINI_API_KEY` | gemini-3.8/3.7/3.6/3.5-flash, gemini-3.5-flash-lite, gemini-3.1-pro-preview, gemini-3.1-flash-lite, gemini-3.1-flash-image, gemini-3.1-flash-lite-image, gemini-3-flash-preview, gemini-3-pro-image, gemini-omni-1.1-flash |
| Anthropic Claude | `claude` | `ClaudeInference` | `claude-opus-5` | `ANTHROPIC_API_KEY` | claude-fable-5-1, claude-fable-5, claude-opus-5, claude-opus-4-8, claude-opus-4-7, claude-opus-4-6, claude-sonnet-5, claude-sonnet-4-6, claude-haiku-4-5 |
| OpenAI | `openai` | `OpenAIInference` | `gpt-5.5` | `OPENAI_API_KEY` | gpt-6-astra, gpt-6-sol, gpt-6-luna, gpt-5.6-sol/terra/luna, gpt-5.5, gpt-5.5-pro, gpt-5.4, gpt-5.4-pro/mini/nano, gpt-5.2, gpt-5.1, o3, o3-pro, gpt-4.1, gpt-4.1-mini, gpt-4o, gpt-4o-mini |
| Meta Muse Spark | `muse_spark` | `MuseSparkInference` | `muse-spark-1.3` | `MODEL_API_KEY`, `META_API_KEY` | muse-spark-1.3, muse-spark-1.3-contributor, muse-spark-1.2, muse-spark-1.2-contributor, muse-spark-1.1 |
| Alibaba Qwen (Model Studio) | `qwen` | `QwenInference` | `qwen3.8-max` | `DASHSCOPE_API_KEY`, `QWEN_API_KEY` | qwen3.8-max, qwen3.8-omni-flash, qwen3.7-plus, qwen3.6-plus, qwen3.5-plus, qwen3-vl-plus, qwen3-vl-flash, qwen-vl-max, qwen-vl-plus |

Notes on hosted models:

- `api_key` may be the key itself or the path of a file holding it. When omitted, the environment variables above are checked in order.
- Hosted wrappers take `model_id`, `max_workers`, `max_retries`, `system_instruction`, `temperature`, `max_tokens` and `timeout` (default 60 s). The Qwen wrapper also takes `region` (`'intl'` by default) and `base_url`.
- Current-generation Claude models (`claude-fable-*`, `claude-opus-5`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-sonnet-5`) and OpenAI reasoning models (GPT-5.x, GPT-6, o-series) reject `temperature`; the wrappers omit it automatically for them.
- The GUI and batch analyzers use `gemini-3.5-flash-lite` as the cheaper Gemini default; `load('gemini')` without a `model_id` uses `gemini-3.8-flash`.
- `list_available_models(api_key)` on a wrapper class returns the live list of models your key can reach; `list_known_models()` returns the curated catalogue offline.

## Local models (Hugging Face weights, no key)

| Family | Key | Wrapper | Default model | 4-bit | Batched | Catalogue |
|---|---|---|---|---|---|---|
| Google Gemma 4 | `gemma4` | `Gemma4Inference` | `google/gemma-4-E2B-it` | no | yes | google/gemma-4-31B-it, -26B-A4B-it, -12B-it (needs transformers >= 5.10), -E4B-it, -E2B-it |
| Meta Llama Vision | `llama` | `LlamaVisionInference` | `meta-llama/Llama-3.2-11B-Vision-Instruct` | yes | no | Llama-4-Scout-17B-16E-Instruct, Llama-4-Maverick-17B-128E-Instruct, Llama-3.2-11B/90B-Vision-Instruct (and base) |
| Meta Muse Glimmer | `muse_glimmer` | `MuseGlimmerInference` | `meta-models/Muse-Glimmer-30B` | yes | yes | One checkpoint; 4-bit fits a 24 GB GPU; needs transformers >= 5.15 |
| Alibaba Qwen (local) | `qwen_vl` | `QwenVisionInference` | `Qwen/Qwen3.5-4B` | yes | yes | Qwen3.8-27B (and -FP8), Qwen3.6-27B/35B-A3B, Qwen3.5 0.8B to 397B-A17B, Qwen3-VL 2B to 235B-A22B Instruct, Qwen2.5-VL 3B to 72B Instruct, Qwen2-VL 2B/7B Instruct |
| Any Hugging Face VLM | `hf` | `HFVisionInference` | `Qwen/Qwen3.5-4B` | yes | yes | `OPEN_VLM_CATALOG` (Qwen, Muse Glimmer, Llama, Gemma 3 / 3n, InternVL3 / 3.5, LLaVA-OneVision, LLaVA-NeXT, Pixtral, Granite Vision) plus any repo with a chat template |
| Meta SAM 3 | `sam3` | `SAM3Inference` | `facebook/sam3` | yes | - | Text-prompted segmentation; used by `SAM3OrthoFeatureExtractor` and `SAM3ImageSegmenter`, not by `AssetAnalyzer` |

Notes on local models:

- Local wrappers take `model_id`, `device` (`'auto'`, `'cuda'`, `'cpu'`), `temperature` and `max_tokens`. The wrappers marked 4-bit also take `load_in_4bit=True`, which quantises with `bitsandbytes` and therefore needs a CUDA GPU.
- `qwen_vl` and `hf` accept model IDs outside the catalogue (`free_form_model`); the others log a warning for unknown IDs.
- Gemma and Llama repositories are gated: accept the licence on the model page and log in with `rapidtools.login()` or `huggingface-cli login`. Wrappers call `ensure_huggingface_login()` before downloading.
- A 24 GB GPU handles every default checkpoint; `google/gemma-4-E2B-it` runs on consumer GPUs with far less memory.
- `pip install rapidtools` requires `transformers>=5.15`, which satisfies every checkpoint in the catalogues.

## Attribute prefixes

`AssetAnalyzer` writes each answer as an attribute named `<prefix>_<key>`. The prefix is the registry key, except that `hf` writes `vlm_*`. Pass `attribute_prefix=` to override it.

| Key | Prefix |
|---|---|
| `gemini`, `claude`, `openai`, `muse_spark`, `qwen` | same as the key |
| `gemma4`, `llama`, `muse_glimmer`, `qwen_vl` | same as the key |
| `hf` | `vlm` |

## Generation options and rate limits

```python
from rapidtools import AssetAnalyzer, RateLimitPolicy
from rapidtools.models import GenerationConfig, load

analyzer = AssetAnalyzer(
    load('openai', api_key='sk-...'),
    prompt='prompts/damage.txt',
    max_workers=4,
    generation=GenerationConfig(json_mode=True, temperature=0.0, max_tokens=512),
    rate_limit=RateLimitPolicy(cooldown_seconds=30.0, max_asset_retries=2),
)
```

- `GenerationConfig` fields: `temperature`, `max_tokens`, `json_mode`, `system_instruction`. They apply per call and map to each provider's native flags.
- `RateLimitPolicy` fields: `cooldown_seconds` (shared pause after a failure, doubling on repeats; `0` disables it) and `max_asset_retries` (extra passes over the assets that failed). Refusals and 4xx responses are returned as failed outputs with `retryable=False` and are not retried.
- Hosted models run `max_workers` threads (five by default); local models run `batch_size` assets per batch and release GPU memory between batches.

## Deprecated analyzer classes

`GeminiAssetAnalyzer`, `ClaudeAssetAnalyzer`, `OpenAIAssetAnalyzer`, `MuseSparkAssetAnalyzer`, `QwenAssetAnalyzer`, `Gemma4AssetAnalyzer`, `LlamaVisionAssetAnalyzer`, `MuseGlimmerAssetAnalyzer`, `QwenVisionAssetAnalyzer` and `HFVisionAssetAnalyzer` still work but are deprecated since 0.2.0. Use `AssetAnalyzer(load(provider, ...))` in new code.

## See also

- [[Vision-Language Models]] for prompt design, structured output and single-image calls.
- [[Installation]] for GPU setup and credentials.
- [[Troubleshooting and FAQ]] for out-of-memory and rate-limit problems.
- API reference: [`rapidtools.models.load`](https://rapid-facility.github.io/rAPIdtools/api/generated/rapidtools.models.load.html), [`GenerationConfig`](https://rapid-facility.github.io/rAPIdtools/api/generated/rapidtools.models.GenerationConfig.html) and the [vision-language models guide](https://rapid-facility.github.io/rAPIdtools/user_guide/vision_language_models.html).
