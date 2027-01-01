---
layout: page
title: Neural Audio Codec
description: What determines the rate–distortion ceiling of scalar-quantized speech codecs? (M.Sc. thesis)
img: assets/img/projects/audio_cod/architecture.png
importance: 2
category: research
# Listening samples: every version must be the same clip (same start time and length).
# src: leave empty to show a placeholder, or set a repo path (/assets/audio/audio_cod/original.wav) or a full https:// URL.
# kbps / pesq / stoi are measured on this clip (LibriSpeech test-clean 1089-134686-0000), not test-set averages.
listening_samples:
  - label: Original
    note: 16 kHz mono reference, uncompressed
    src: /assets/audio/audio_cod/source.wav
  - label: EntroCodec, Phase G
    note: this project, final model at 3-bit
    kbps: "5.67"
    pesq: "1.381"
    stoi: "0.842"
    src: /assets/audio/audio_cod/reconstructed.wav
  - label: EnCodec 6 kbps (Meta)
    note: neural reference codec at the closest bitrate
    kbps: "6.00"
    pesq: "3.230"
    stoi: "0.944"
    src: /assets/audio/audio_cod/reconstructed_encodec_6kbps.wav
  - label: AAC-LC
    note: classical reference codec, at about 2.3× the bitrate
    kbps: "12.85"
    pesq: "1.540"
    stoi: "0.843"
    src: /assets/audio/audio_cod/reconstructed_aac.wav
---

**EntroCodec** — a causal, streaming-capable neural speech codec built as the instrument for a controlled empirical study, not an attempt to beat state-of-the-art systems. M.Sc. thesis at TU Ilmenau, Faculty of Electrical Engineering and Information Technology — supervised by **Prof. Gerald Schuller** (TU Ilmenau), co-supervised by **Andreas Brendel** (Fraunhofer IIS, Erlangen).

## Listen

The same speech clip, uncompressed and then processed by EntroCodec and two reference codecs. Headphones recommended.

{% for sample in page.listening_samples %}

<div class="mb-4">
  <div><strong>{{ sample.label }}</strong> – {{ sample.note }}</div>
  {% if sample.kbps %}
  <div><small>{{ sample.kbps }} kbps · PESQ-WB {{ sample.pesq }} · STOI {{ sample.stoi }}</small></div>
  {% endif %}
  {% if sample.src %}
  <audio controls preload="metadata" style="width: 100%" src="{{ sample.src | relative_url }}" aria-label="{{ sample.label }}"></audio>
  {% else %}
  <div class="py-2"><em>Audio sample coming soon.</em></div>
  {% endif %}
</div>
{% endfor %}

Bitrate, PESQ-WB and STOI are measured on this clip. EntroCodec and EnCodec score higher on it than they do on average; see [Results](#results) for the 40-speaker averages. Speech clip (`1089-134686-0000`) from [LibriSpeech](https://www.openslr.org/12) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); the processed versions are modified from the original.

## The question

When a neural speech codec uses scalar quantization and a fixed, non-learned entropy coder, what actually sets its quality ceiling — quantizer resolution, or the information content the training objective places in the latent?

## Approach

An eight-phase controlled curriculum, not a hyperparameter sweep: each phase starts from an earlier checkpoint and changes exactly one aspect of the training objective, holding architecture and data fixed. Phases A, B and C build on each other; D, D-VAE, E and F all branch from C, so each is compared against the same baseline; G fine-tunes F. That single-variable-at-a-time design is what makes the result attributable to a specific cause rather than an aggregate correlation.

{% include figure.liquid path="assets/img/projects/audio_cod/architecture.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Causal transformer encoder/decoder with a 32-dim scalar-quantized bottleneck (12x spatial + 20x temporal reduction), 3-bit quantization, zlib entropy coding." %}

A causal transformer encoder/decoder (~21.8M params) compresses 16kHz speech through a 32-dimension bottleneck, 3-bit uniform-quantized and zlib-coded, to ~6.0 kbps. zlib is used deliberately for its lack of learned adaptivity — because it only exploits generic statistical redundancy, its achieved compression ratio is an unbiased probe of the latent's own Shannon entropy.

## Finding

Latent entropy sets the ceiling — not quantizer resolution:

{% include figure.liquid path="assets/img/projects/audio_cod/entropy_quality_scatter.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Latent entropy against PESQ-WB and STOI for each training phase. The two phases that deliberately lower entropy (squares) score lowest on both metrics." %}

- **Entropy and quality move together, in both directions**, across the training curriculum. The deliberate counter-experiment (Phase D-VAE: a KL term that directly penalizes latent entropy, with no change to the reconstruction loss) drops entropy from ~1.5 to 1.11 bits — and quality drops with it. That's the piece that turns correlation into evidence. A second, independent method (Phase D-Entropy: a soft penalty on the latent's symbol entropy, no VAE) lowers entropy further, to 1.02 bits, and costs more quality (PESQ 1.184, STOI 0.734).
- **Adding quantization bits stops helping.** Sweeping Phase G's trained weights from 1-bit to 6-bit at inference (no retraining): 1→3-bit produces real gains, but 3→6-bit raises bitrate 2.5× (6.05 → 15.34 kbps) while STOI moves only 0.803 → 0.837.

{% include figure.liquid path="assets/img/projects/audio_cod/rd_curve.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Rate-distortion sweep, 1-bit through 6-bit quantization, against EnCodec for reference." %}

- **Causality isn't why a gap to EnCodec remains.** A non-causal version (bidirectional attention) trained through the full curriculum scores slightly lower than the causal model (PESQ 1.173 vs. 1.242), so the real-time constraint does not explain the 1.58-point PESQ gap. The paper's argument is that EnCodec's adversarial training produces a fundamentally different latent-shaping signal than any reconstruction-based loss used here can supply.

## Results

Evaluated on LibriSpeech `test-clean` (40 speakers, 5-second clips, 16 kHz mono):

| Codec                            | Bitrate       | PESQ-WB   | STOI      |
| -------------------------------- | ------------- | --------- | --------- |
| AAC-LC                           | 15.8 kbps     | 1.670     | 0.860     |
| EnCodec 6.0 kbps (Meta)          | 6.0 kbps      | 2.823     | 0.940     |
| **EntroCodec — Phase G (final)** | **6.05 kbps** | **1.242** | **0.803** |

The contribution is the controlled evidence for _why_ scalar-quantization codecs hit their quality ceiling, not closing the gap to systems with structurally different architectures (EnCodec uses residual vector quantization and adversarial training, neither replicated here).

## Known limitations — disclosed

- An earlier version had a masking bug (`torch.triu`/`torch.tril`) that made the intended 200-frame attention window a no-op. The results on this page come from the corrected model.
- No positional encoding — temporal order comes from causal convolutions and the causal attention mask only.
- Dropout was never active in any training run; regularization came only from noise augmentation and the D-VAE phase's KL term.

## Stack

Python, PyTorch, torchaudio, causal transformers, scalar quantization + zlib entropy coding, PESQ, STOI, LibriSpeech.

## Status

The 20 CP research project is complete — project Exposé submitted, manuscript in preparation. The M.Sc. thesis (30 CP) extends it, testing whether the entropy-quality coupling generalizes to music, other latent widths, and vector quantization.

**Code:** [github.com/awais-de/audio_cod](https://github.com/awais-de/audio_cod)
