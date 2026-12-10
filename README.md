# Train a Small DNA Language Model — Beginner Tutorial


Building a GPT-style genome language model with architecture ablations and causal circuit analysis.


## Summary
I explored what the genome language model Learns: Depth, Attention and Emergent Circuits. Full reporting is available here. 
https://blaiseenuh.com/posts/dna-language-model-report.html

### Transformer Architecture
The full DNAGPT stack: embeddings → N× transformer blocks (causal self-attention + feed-forward) → language model head.

![Transformer Architecture](docs/figures/transformer_architecture.png)

### Training — Loss & Perplexity Curves
Loss and perplexity dropping below both baselines across 3 000 training iterations.

![Loss and Perplexity Curves](docs/figures/loss_perplexity.png)

### Evaluation — Real vs Generated 3-mer Frequencies
Side-by-side 3-mer frequency comparison between real genome sequence and model-generated DNA (correlation ≈ 0.96).

![3-mer Frequency Comparison](docs/figures/kmer_comparison.png)

## What's inside so far

| File | What it is | 
|------|-----------|
| `dna_language_model_tutorial.ipynb` | The main event. A runnable notebook that downloads real genomes, builds a Transformer from scratch in PyTorch, trains it, evaluates it, and generates new DNA. Explanations interleaved with code. |
| `dna_ablation_heads_and_blocks.ipynb` | Controlled research ablation notebook investigating how attention head size (`d_h`), block depth (`n_layer`), block width (`n_embd`), and FFN expansion (`ffn_mult`) impact prediction perplexity, biological k-mer fidelity, and attention patterns. |
| `dna_mechanistic_interpretability.ipynb` | Side-by-side behavioral and mechanistic interpretability study comparing `Baseline` (341K) vs. `Comb_L4` (1.20M): 6 genomic behavioral probes, Logit Lens, Direct Logit Attribution, full 9-vs-32 head taxonomy, causal activation patching, FFN neuron selectivity, and representation geometry. |
| `REPORT.md` | Accessible executive summary of the entire project highlighting the five most important empirical & mechanistic findings with key figures. |
| `NOTES.md` | Plain-language companion: concept deep-dives + a full glossary. Read alongside the notebook or on its own. |
| `docs/slides.html` | Interactive 14-slide lecture deck with speaker notes, code walkthroughs, and result figures for teaching this notebook end-to-end. |
| `diagrams/` | The figures used throughout (pipeline, tokenization, attention mask, Transformer block, plus real result plots). |

## Requirements

- Python 3.9+
- `pip install torch matplotlib requests`
- **No GPU required.** Defaults train in ~2–3 minutes on a plain CPU. A GPU (e.g. free Google Colab) lets you scale up.

## How to run

**Google Colab (easiest):** upload the notebook → `Runtime → Run all`. For a GPU: `Runtime → Change runtime type → T4 GPU` (optional).

## Expected result

Validation **perplexity** drops from ~4.9 to about **3.7**, beating both the uniform baseline (4.0) and the base-composition baseline (~3.87) — demonstrating the model learned real dependencies between bases, not just letter frequencies. Generated DNA reproduces real 3-mer frequencies with correlation ~0.7–0.8.

## A note on the data

The genomes are pulled from public FASTA files on GitHub so the tutorial is fully reproducible with no account or download portal. The final notebook section shows how to swap in larger genomes (e.g. *E. coli* from Ensembl) if using more data.
