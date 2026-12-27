# Digital Technology and Resource Use in Water and Energy Systems

This repository accompanies *Digital Technology and Resource Use in Water and Energy Systems: A Socio-Technical Evidence Synthesis* (SDG 6 and SDG 7). A single script reproduces the quantitative analysis and manuscript figures. No notebook, additional project modules, remote data access or working-directory configuration is needed for the standard run.

## Run

Use a fresh environment with CPython 3.9–3.12. The reference run used CPython 3.9.6 and the exact versions in requirements.txt.

```sh
python -m pip install -r requirements.txt
python sdg67.py
```

The script alone is sufficient once NumPy, pandas, SciPy, NetworkX, Matplotlib and scikit-learn are installed. Use a new folder for another run, for example `python sdg67.py --out replication`. The script refuses to overwrite a nonempty output directory. Keep assertions enabled. The default run includes all simulations and produces a few hundred files.

## Outputs in sdg67_results

| Directory | Contents |
| --- | --- |
| figures | Figures 1 through 7 and S1 through S2, each in PNG, SVG and PDF |
| tables | Tables 1 through 4 and S1, agreement by field and question, sensitivity analyses, cross-tabulations, quantity comparisons and report-to-theory network files |
| text_networks | Embeddings, cosine matrices, graph files, edge and node statistics, community agreement, permutation draws, balanced samples, degree-preserving rewiring and threshold checks |
| inputs | Extracted study data in JSON and CSV, with identifiers linking reports, endpoint codes, relationships and source locators |

The run summary in `run.json` records package versions, network sizes and input mode. The checksums in `sha256.json` cover the run files. Graphics metadata, fonts, timestamps and platform differences may affect file hashes.

## What the analysis represents

* The selection ledger covers 434 records. Removing 15 duplicate copies and excluding 177 distinct reports leaves 242 reports, including all 13 joint-domain reports. D1 denotes a duplicate, D2 insufficient material, D3 a non-substantive domain, D4 no qualifying digital function and D5 no digital/change link.
* The analysis separates 67 endpoints from 44 reports and 35 contextual claims from 31 reports. One report contributed to both. The 16 quantity comparisons from 12 reports include 11 decreases, three increases and two conditional findings. A reduction in grid purchases can reflect supply substitution. These counts do not estimate a pooled effect.
* The theory graph aggregates 112 endpoint assignments into 74 report–category links. The five relationship categories can overlap. U marks unresolved evidence. Figure 7 counts comparisons. Figure 6 counts reports and links.
* Gwet’s unweighted AC1 uses three response options and 249 paired field decisions for 97 preselected claims from 30 reports. Independent decisions determine Table 2. Clarifications are analysed separately. The task assessed support for fixed claims. It did not estimate agreement in discovering all relevant passages.
* The text network retains all nodes at the highest cosine threshold that connects at least 80% of them in one component. The source-paragraph graphs contain 1,623 edges for 242 reports and 1,479 for 235. Both retain all joint reports. Seed 42 governs 10,000 label permutations, 500 balanced subsamples and 1,000 rewiring replicates per applicable scenario. Text similarity may reflect shared vocabulary. Undefined centrality differences remain missing.
* The script starts from recorded decisions. It cannot repeat the original searches, replace source appraisal or generate independent human ratings. Table 4, interpretation notes and illustrative case descriptions are authored synthesis. The code exports these alongside computed results.

## Data and optional embedding rebuild

The script contains compressed JSON and two numeric matrices. It decodes these data without executing them. Original paper files, verbatim evidence passages, private filesystem paths and reviewer comments are excluded.

The default calculation starts with 242 normalised 768-dimensional vectors per text preparation and recomputes similarities. An optional local rebuild requires authorised input texts and the pinned model cache. The reference environment also used torch 2.8.0, sentence-transformers 5.1.2, transformers 4.57.6, huggingface-hub 0.36.2, tokenizers 0.22.2, einops 0.8.2 and safetensors 0.7.0.

```sh
python sdg67.py --reembed embedding_inputs.json --out rebuilt
```

Supply a JSON object with arrays named `original_source` and `historical_sections` in embedding row order. Each object has `paper_id` and either the prepared `text` or the raw `paragraphs` array (first mode) or `full_text` string (second mode). The script joins body paragraphs with newlines, takes 9,000 characters, prefixes `search_document: `, checks the input hashes and limits encoding to 2,048 tokens. The optional mode runs the cached Nomic model implementation. Only use a trusted cache. The model revision is `e9b6763023c676ca8431644204f50c2b100d9aab` for nomic-ai/nomic-embed-text-v1.5 and the implementation revision is `7710840340a098cfb869c4f65e87cf2b1b70caca`.

The MIT licence covers the software. Rights in the source publications remain with their respective holders. For reproducibility, cite the exact Git commit used.
