# Investigating Code Similarity Patterns in LLM-Generated and Human-Written Programming Solutions (CSEDU 2026)

This repository contains the dataset and analysis scripts for the paper **"Investigating Code Similarity Patterns in LLM-Generated and Human-Written Programming Solutions"**, presented at the 18th International Conference on Computer Supported Education ([CSEDU 2026](https://csedu.scitevents.org/Home.aspx)), Benidorm, Spain. The paper received the **Best Position Paper Honorable Mention**.

**Authors:** Paulina Gacek, Bartosz Gdowski, Konrad Szymański, Wojciech Żmuda
(AGH University of Krakow, Faculty of Electrical Engineering, Automatics, IT and Biomedical Engineering)

Original repository: [paulinagacek/leetcode-dataset](https://github.com/paulinagacek/leetcode-dataset)

## My contribution

I worked on the data generation for the study: automation scripts that collected and generated the solutions in the dataset. I am also a co-author of the paper.

## Dataset

The dataset contains **9,000 Python solutions** to **100 LeetCode Medium** problems:

| Source | Solutions | Folder |
| --- | --- | --- |
| Human, community solutions submitted before December 2022 (no LLM contamination) | 5,000 | `human_medium/` |
| GPT-5.2, zero-shot prompting | 2,000 | `ai_medium/` |
| Gemini 3 Flash, zero-shot prompting | 2,000 | `ai_medium/` |

The problems cover dynamic programming, graph traversal, greedy algorithms and other common paradigms.

## Repository structure

```
human_medium/            human solutions, one folder per problem
ai_medium/               LLM solutions, one folder per problem
prompts/                 prompts used to generate the LLM solutions
official_solutions/      official LeetCode solutions
obfuscation/             multi-level code obfuscator (lexical, structural, control flow)
obfuscated_solutions/    obfuscated versions of the official solutions
analysis/                scripts used for the results in the paper
get_human_solutions.py   collects community solutions
get_official_solutions.py
leetcode_problems.csv    list of problems
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running the analysis

Run the scripts from the repository root:

```bash
python analysis/structural_analysis.py           # AST-based structural similarity
python analysis/comments_similarity_analysis.py  # TF-IDF similarity of comments
python analysis/identifier_diversity_analysis.py # identifier entropy and overlap
```

Plots are saved to `plots/`.

## Methodology

1. **Structural similarity:** Jaccard overlap of hashed AST subtrees computed on normalized code.
2. **Comments:** TF-IDF cosine similarity of comments and docstrings.
3. **Identifiers:** Shannon entropy of identifier names and Jaccard overlap of user-defined identifiers between solutions.

## Key findings

- **Structural convergence:** LLM solutions are much more alike than human ones. Intra-group structural similarity is above **75%** for both models and about **28%** for humans.
- **Model-specific signatures:** GPT-5.2 tends to produce short, structurally cloned solutions, while Gemini 3 Flash produces longer, templated documentation.
- **Lexical determinism:** both models reuse the same identifier names and comment patterns across independent generations.