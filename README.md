# EnViT5 Translation, GGUF Q4_K_M

Unofficial conversion of [VietAI/envit5-translation](https://huggingface.co/VietAI/envit5-translation) (English ↔ Vietnamese) for [llama.cpp](https://github.com/ggml-org/llama.cpp). It is not affiliated with or endorsed by VietAI. All credit for the model goes to its authors.

Download `envit5-translation-q4_k_m.gguf` (176 MB) from [Releases](https://github.com/pzskyz/envit5-translation-gguf/releases).

SHA-256: `97e05031ee9fe581759aa60b7835f9ddf92dfa50cb44cffc2f4219fac75fb981`

## Changes from the original

- Converted the PyTorch weights (revision `840bc88104d5a4277af740eaedb024df8c3093e7`) to GGUF with llama.cpp commit `5090ef2882aa8c665218b633b840ef48afd186c0`.
- Quantized to Q4_K_M. No retraining or fine-tuning.

On 250 English to Vietnamese sentences from the OPUS-100 test set, greedy decoding scored chrF2 45.2, against 45.6 for the unquantized conversion.

## Usage

This is an encoder-decoder (T5) model.

- Start the input with its language: `en: <English text>` or `vi: <Vietnamese text>`, and end it with the `</s>` token.
- The output starts with a language tag such as `vi:`, which you should remove.
- The vocabulary has no byte fallback. Remove characters it lacks, such as emoji or Chinese, because llama.cpp throws an exception on them.

## License

The original model is published under the tag **OpenRAIL** ([about OpenRAIL](https://huggingface.co/blog/open_rail)), and this conversion is shared under the same terms. Use restrictions carry over to this file and to anything derived from it; pass them on and credit the original authors if you redistribute it.

The original was trained on [MTet](https://research.vietai.org/mtet/) and [PhoMT](https://github.com/VinAIResearch/PhoMT). Check the terms of those datasets too, especially before commercial use.

## Citation

Ngo et al., [MTet: Multi-domain Translation for English and Vietnamese](https://arxiv.org/abs/2210.05610), 2022.
