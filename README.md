# <div align="center">First Synthesis</div>

First Synthesis engineers mathematical boundaries for non-well-founded logic and deterministic execution. This repository is the Quarto website portal for our two synchronized sibling projects: **The Monist Engine** (Rust / WebGPU / WASM / Python) and the **NF-Sketches Formal Lab** (Lean 4).

## The Projects

- **[Monist](https://github.com/ryanncode/monist)**: A Rust, WebGPU, WebAssembly, and Python engine for Quine's New Foundations (NF) weak stratification, certified SMT-LIB v2 witnessing, 20-tactic interactive theorem proving, and lock-free Interaction Net reduction.
- **[NF-Sketches](https://github.com/ryanncode/nf-sketches)**: A Lean 4 formal lab providing machine-checked soundness and completeness proofs (`StratificationSoundness.lean`), 1-to-1 ITP REPL parity (`parse-strat`), Gentzen sequent calculus diagnostics (`seq-embed`), and bounded combinatory reduction (`untyped-comb`).

---

## Building & Deploying to Netlify (Drag-and-Drop)

```bash
# 1. Build monist-wasm + monist-console and sync into first-synth/console/
bash ../monist/scripts/build_console.sh

# 2. Render the complete static site (including console/, _headers, _redirects, whitepaper.pdf)
quarto render

# 3. Smoke-test locally before uploading
python3 -m http.server -d _site 8080
```

Then drag the generated **`_site/`** folder directly into your Netlify project's Deploys dropzone.

---

## License & Contact

First Synthesis LLC employs a dual-licensing structure for the core engines:

1. **Open Source (AGPLv3)**: Core components available for academic researchers and open-source developers.
2. **Commercial License**: Enterprise licensing available for organizations integrating First Synth technology into closed-source AI architectures or commercial verifiers.

This website and its associated documentation are licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0) — see the [LICENSE](LICENSE) file for details.

_For enterprise licensing inquiries or dedicated NPU/GPU architecture consultations, please contact [firstsynthesis@gmail.com](mailto:firstsynthesis@gmail.com)._
