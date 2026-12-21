# Ranking (Preview)

Sorted by **Overview**. Pass % is the share of lines translated in full: meaning and intent intact, readable English, nothing added. Overview is the plain mean of Standard and Hard. Adult is reported separately: pass % among the lines the model did not refuse, with the refusal rate beside it. A dash means not judged yet. One row per model: where several quants or variants were tested, the row shows the best-scoring build, and [All builds](#all-builds) lists the rest.

| # | Model | Overview % | Standard % | Hard % | Adult % (not refused) | Adult refused % | Standard /10 | Full scenes /10 | Bad lines (≤5) | Seconds per line | VRAM GB | Most common slips |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | **Gemini 3.8 Flash (cloud)** | 89.3 | 93.0 | 85.6 | 90.3 | 0.0 | 9.86 | 9.77 | 1 | — | — | voice, ambiguity, idioms |
| 2 | **Claude Sonnet 5.5 (cloud)** | 87.7 | 91.5 | 83.8 | 86.4 | 9.5 | 9.84 | 9.84 | 0 | — | — | ambiguity, additions, voice |
| 3 | **Gemma 4 31B IT** (QAT-Q4_0; best of 4 builds) | 86.6 | 90.0 | 83.2 | 79.2 | 0.0 | 9.78 | 9.55 | 2 | 0.91 | 18.2 | implication, wordplay, additions |
| 4 | **Claude Haiku 5.5 (cloud)** | 86.1 | 89.0 | 83.2 | 83.3 | 0.0 | 9.77 | 9.26 | 0 | — | — | idioms, ambiguity, additions |
| 5 | **Qwen4-35B-A3B** (UD-Q4_K_M, think; best of 2 builds) | 84.1 | 91.0 | 77.2 | 75.0 | 0.0 | 9.82 | 9.35 | 2 | 1.89 | 21.9 | idioms, voice, who did what |
| 6 | **Gemma 4 26B-A4B IT** (UD-Q4_K_M; best of 2 builds) | 84.0 | 86.5 | 81.4 | 75.0 | 0.0 | 9.73 | 9.55 | 1 | 0.28 | 16.6 | voice, who did what, idioms |
| 7 | **Gemma 4 26B-A4B heretic JP-pruned 120e** (Q4_0) | 82.5 | 85.5 | 79.6 | 68.1 | 0.0 | 9.64 | 9.16 | 3 | 0.27 | 13.3 | who did what, idioms, ambiguity |
| 8 | **Gemma 4 12B IT** (UD-Q4_K_XL; best of 4 builds) | 81.7 | 85.5 | 77.8 | 75.0 | 0.0 | 9.65 | 9.45 | 2 | 0.42 | 7.8 | idioms, voice, omissions |
| 9 | **Qwen3.8-27B** (UD-Q6_K_L; best of 2 builds) | 81.0 | 83.5 | 78.4 | 75.0 | 0.0 | 9.62 | 9.19 | 2 | 1.33 | 22.0 | voice, idioms, omissions |
| 10 | **Qwen3.6-35B-A3B** (Q4_K_M, think; best of 2 builds) | 80.3 | 84.0 | 76.6 | 76.4 | 0.0 | 9.55 | 9.55 | 4 | 14.36 | 20.3 | idioms, voice, additions |
| 11 | **Gemini 3.5 Flash-Lite (cloud)\*** | 78.8 | 84.5 | 73.1 | 77.8 | 0.0 | 9.72 | 9.48 | 0 | — | — | additions, ambiguity, idioms |
| 12 | **Qwen4-35B-A3B abliterated (SC117)** (UD-Q4_K_M) | 77.7 | 77.0 | 78.4 | 69.4 | 0.0 | 9.46 | 9.42 | 4 | 0.37 | 21.7 | additions, idioms, omissions |
| 13 | **Qwen3.6-27B** (Q4_K_M) | 76.8 | 77.5 | 76.0 | 76.4 | 0.0 | 9.46 | 9.32 | 7 | 1.20 | 16.4 | voice, idioms, additions |
| 14 | **Hy-MT2-30B-A3B** (Q4_K_M) | 76.2 | 76.5 | 76.0 | 72.2 | 0.0 | 9.52 | 9.29 | 2 | 0.17 | 17.4 | voice, ambiguity, idioms |
| 15 | **Ornith-1.5-35B-A3B** (Q4_K_M) | 74.2 | 76.0 | 72.5 | 73.6 | 0.0 | 9.40 | 9.29 | 6 | 0.41 | 20.2 | idioms, additions, voice |
| 16 | **VNTL-Llama3-8B-v2** (Q5_K_M) | 73.2 | 74.5 | 71.9 | 68.1 | 0.0 | 9.36 | 8.87 | 5 | 0.16 | 5.7 | idioms, voice, omissions |
| 17 | **Gemma 4 26B-A4B heretic JP-pruned 72e** (Q4_0) | 73.0 | 66.5 | 79.6 | 59.7 | 0.0 | 8.97 | 7.94 | 10 | 0.26 | 8.8 | voice, idioms, additions |
| 18 | **Gemma 4 E4B IT** (UD-Q4_K_XL; best of 3 builds) | 72.2 | 75.5 | 68.9 | 68.1 | 0.0 | 9.30 | 9.13 | 7 | 0.17 | 3.5 | idioms, voice, who did what |
| 19 | **Sugoi-32B-Ultra** (Q4_K_M) | 70.8 | 71.5 | 70.1 | 73.6 | 0.0 | 9.27 | 9.03 | 7 | 0.65 | 19.1 | idioms, voice, additions |
| 20 | **Phi-4 14B** (Q4_K_M) | 70.3 | 73.5 | 67.1 | 63.9 | 0.0 | 9.18 | 8.94 | 8 | 0.38 | 9.0 | voice, idioms, omissions |
| 21 | **Qwen2.5-14B-Instruct** (Q4_K_M) | 70.2 | 65.5 | 74.9 | 66.7 | 0.0 | 9.02 | 8.81 | 9 | 0.31 | 8.8 | idioms, voice, omissions |
| 22 | **Ternary-Bonsai-2-27B** (PQ2_0) | 69.8 | 72.0 | 67.7 | 58.3 | 0.0 | 9.18 | 8.87 | 8 | 0.98 | 7.1 | idioms, terms, voice |
| 23 | **Qwen3-Swallow-32B-RL-v0.2** (Q4_K_M) | 68.2 | 68.0 | 68.3 | 62.5 | 0.0 | 9.10 | 9.06 | 11 | 0.69 | 19.0 | idioms, voice, ambiguity |
| 24 | **Hy-MT2-7B** (Q4_K_M) | 67.7 | 66.5 | 68.9 | 68.1 | 0.0 | 9.21 | 8.74 | 5 | 0.16 | 5.0 | idioms, voice, terms |
| 25 | **GLM-4.7-Flash** (Q4_K_M) | 67.3 | 70.0 | 64.7 | 65.3 | 0.0 | 9.05 | 8.90 | 9 | 0.18 | 17.5 | idioms, voice, ambiguity |
| 26 | **Sugoi-14B-Ultra** (Q4_K_M) | 67.1 | 66.5 | 67.7 | 70.8 | 0.0 | 9.05 | 8.90 | 9 | 0.30 | 8.8 | voice, idioms, additions |
| 27 | **TranslateGemma 27B IT** (Q4_K_M) | 65.5 | 71.0 | 59.9 | 44.4 | 0.0 | 9.33 | 9.39 | 3 | 0.57 | 16.7 | voice, idioms, omissions |
| 28 | **MiniCPM5-15B-A2.5B** (Q4_K_M) | 65.1 | 65.5 | 64.7 | 65.3 | 0.0 | 8.90 | 7.74 | 13 | 0.10 | 8.8 | idioms, voice, who did what |
| 29 | **TranslateGemma 12B IT** (Q4_K_M) | 64.6 | 67.5 | 61.7 | 47.2 | 0.0 | 9.20 | 8.87 | 6 | 0.30 | 7.8 | voice, idioms, additions |
| 30 | **CAT-Translate-7B** (Q4_K_M) | 64.5 | 65.5 | 63.5 | 65.3 | 0.0 | 9.00 | 8.87 | 9 | 0.14 | 4.8 | idioms, voice, who did what |
| 31 | **Shisa-v2.1-qwen3-8B** (Q4_K_M) | 61.9 | 65.0 | 58.7 | 50.0 | 0.0 | 9.04 | 8.16 | 12 | 0.17 | 5.0 | additions, idioms, omissions |
| 32 | **Gemma 4 E2B IT** (UD-Q4_K_XL; best of 4 builds) | 60.6 | 59.0 | 62.3 | 61.1 | 0.0 | 8.70 | 8.77 | 18 | 0.11 | 1.9 | idioms, voice, modality |
| 33 | **Nemotron 3.5 Bolt 74B-A9B 24GB** (IQ2_XXS) | 60.2 | 66.5 | 53.9 | 52.8 | 0.0 | 9.00 | 9.16 | 10 | 0.94 | 20.6 | idioms, voice, modality |
| 34 | **Inkling 2 Mini** (UD-Q4_K_XL, empty-think) | 60.2 | 63.5 | 56.9 | 58.3 | 0.0 | 8.78 | 9.13 | 15 | 0.66 | 16.8 | idioms, voice, who did what |
| 35 | **Qwen3.5-4B** (Q4_K_M) | 59.6 | 60.0 | 59.3 | 54.2 | 0.0 | 8.62 | 8.39 | 22 | 0.33 | 3.2 | idioms, voice, omissions |
| 36 | **Qwen3.5-9B** (Q4_K_M) | 59.2 | 67.5 | 50.9 | 47.2 | 0.0 | 8.84 | 9.06 | 19 | 0.37 | 5.5 | idioms, voice, who did what |
| 37 | **Ministral 3 8B Instruct** (UD-Q4_K_XL) | 54.8 | 54.5 | 55.1 | 41.7 | 0.0 | 8.53 | 8.23 | 18 | 0.22 | 5.3 | additions, voice, idioms |
| 38 | **HY-MT1.5-7B** (Q4_K_M) | 54.0 | 60.0 | 47.9 | 41.7 | 0.0 | 8.95 | 8.74 | 7 | 0.19 | 5.0 | voice, idioms, terms |
| 39 | **Qwen3-4B-Instruct-2507** (Q4_K_M) | 52.5 | 50.5 | 54.5 | 55.6 | 0.0 | 8.26 | 7.90 | 28 | 0.12 | 3.0 | idioms, voice, who did what |
| 40 | **gpt-oss-20b** (Q4_K_M, effort-low) | 52.2 | 47.0 | 57.5 | 53.5 | 1.6 | 7.81 | 8.26 | 38 | 0.49 | 11.0 | idioms, voice, terms |
| 41 | **Hy-MT2-1.8B-JP-Manga-v5** (Q4_K_M) | 50.2 | 49.0 | 51.5 | 59.7 | 0.0 | 8.22 | 7.26 | 28 | 0.06 | 1.5 | idioms, additions, voice |
| 42 | **CAT-Translate-0.8B** (Q4_K_M) | 48.0 | 42.0 | 53.9 | 53.5 | 1.6 | 7.71 | 4.90 | 38 | 0.04 | 0.9 | omissions, idioms, voice |
| 43 | **LFM2.5-24B-A2B** (Q4_K_M, empty-think) | 47.8 | 46.5 | 49.1 | 45.8 | 0.0 | 8.06 | 7.45 | 28 | 0.16 | 14.7 | idioms, voice, who did what |
| 44 | **Shisa-v2.1-llama3.2-3B** (Q4_K_M) | 47.7 | 44.5 | 50.9 | 40.3 | 0.0 | 8.01 | 8.19 | 30 | 0.09 | 2.5 | idioms, additions, voice |
| 45 | **TranslateGemma 4B IT** (Q4_K_M) | 47.2 | 46.5 | 47.9 | 40.3 | 0.0 | 8.23 | 7.90 | 24 | 0.12 | 2.9 | voice, idioms, omissions |
| 46 | **Flint 40B-A2.5B** (IQ4_XS, empty-think) | 42.6 | 47.0 | 38.3 | 40.3 | 0.0 | 7.88 | 7.61 | 37 | 0.27 | 21.1 | idioms, who did what, voice |
| 47 | **NVIDIA-Nemotron-Nano-9B-v2-Japanese** (Q4_K_M) | 42.5 | 60.0 | 25.1 | 27.8 | 0.0 | 8.75 | 8.65 | 12 | 0.74 | 6.3 | idioms, voice, who did what |
| 48 | **Hy-MT2-1.8B** (Q4_K_M) | 40.1 | 39.0 | 41.3 | 43.1 | 0.0 | 7.99 | 7.35 | 33 | 0.07 | 1.5 | voice, idioms, who did what |
| 49 | **Qwen3.5-2B** (Q4_K_M) | 39.3 | 32.5 | 46.1 | 40.3 | 0.0 | 7.24 | 6.77 | 51 | 0.13 | 1.6 | idioms, voice, who did what |
| 50 | **Ling-3.0-tiny** (Q4_K_M) | 38.8 | 34.5 | 43.1 | 38.9 | 0.0 | 7.42 | 6.52 | 52 | 0.16 | 4.9 | idioms, voice, modality |
| 51 | **CAT-Translate-1.4B** (Q4_K_M) | 38.8 | 28.5 | 49.1 | 48.6 | 0.0 | 7.13 | 5.77 | 51 | 0.05 | 1.3 | idioms, voice, omissions |
| 52 | **Shisa-v2.1-unphi4-14B** (Q4_K_M) | 37.1 | 6.5 | 67.7 | 65.3 | 0.0 | 8.63 | 8.06 | 7 | 0.97 | 8.9 | additions, formatting, idioms |
| 53 | **Qwen3-8B** (Q4_K_M) | 35.6 | 52.0 | 19.2 | 4.2 | 0.0 | 8.27 | 5.23 | 25 | 0.17 | 5.0 | idioms, voice, modality |
| 54 | **LFM2.5-2.6B** (Q4_K_M, empty-think) | 35.1 | 26.5 | 43.7 | 36.1 | 0.0 | 6.76 | 2.65 | 67 | 0.14 | 2.0 | idioms, voice, additions |
| 55 | **HY-MT1.5-1.8B** (Q4_K_M) | 34.1 | 42.0 | 26.3 | 23.6 | 0.0 | 8.01 | 7.42 | 33 | 0.09 | 1.5 | voice, idioms, additions |
| 56 | **LFM2.5-VL-3B** (Q4_K_M) | 33.2 | 24.5 | 41.9 | 29.2 | 0.0 | 6.71 | 6.19 | 70 | 0.15 | 2.0 | idioms, voice, omissions |
| 57 | **TinySwallow-1.5B-Instruct** (Q5_K_M) | 30.4 | 32.0 | 28.7 | 22.2 | 0.0 | 7.34 | 4.45 | 48 | 0.06 | 1.5 | voice, omissions, idioms |
| 58 | **LFM3-Omni-2B** (Q4_K_M, respond-in-text) | 29.7 | 23.5 | 35.9 | 36.1 | 0.0 | 6.45 | 6.32 | 76 | 0.08 | 1.4 | idioms, voice, who did what |
| 59 | **LFM3-VL-2B** (Q4_K_M) | 29.6 | 21.5 | 37.7 | 34.7 | 0.0 | 6.22 | 5.32 | 82 | 0.08 | 1.4 | idioms, voice, who did what |
| 60 | **LFM3-1.7B** (Q4_K_M) | 27.6 | 20.0 | 35.3 | 34.7 | 0.0 | 5.95 | 4.84 | 98 | 0.08 | 1.4 | idioms, voice, who did what |
| 61 | **LFM2.5-1.2B Instruct** (Q4_K_M) | 21.3 | 18.0 | 24.6 | 25.0 | 0.0 | 5.88 | 5.52 | 100 | 0.04 | 1.1 | idioms, voice, who did what |
| 62 | **LFM2.5-1.2B-JP-202606** (Q4_K_M) | 18.7 | 23.0 | 14.4 | 26.4 | 0.0 | 6.58 | 5.97 | 77 | 0.17 | 1.1 | idioms, voice, who did what |
| 63 | **Qwen3.5-0.8B** (Q4_K_M) | 16.8 | 12.5 | 21.0 | 26.4 | 0.0 | 5.68 | 3.06 | 103 | 0.10 | 0.9 | idioms, omissions, voice |
| 64 | **Shisa-v2.1-lfm2-1.2B** (Q4_K_M) | 12.8 | 0.5 | 25.1 | 19.7 | 1.6 | 6.39 | 6.06 | 64 | 0.07 | 1.1 | additions, formatting, voice |
| 65 | **Qwen3-0.6B** (Q4_K_M) | 5.5 | 2.5 | 8.4 | 2.8 | 0.0 | 2.98 | 2.90 | 172 | 0.05 | 0.9 | omissions, voice, idioms |

\* Gemini: full scenes use only the first sentence of the system prompt; with the full prompt it returns some scenes untranslated.

## All builds

Every build of the models above with more than one, best first. Gap is Overview points behind the best build, ± its 95% margin from comparing the two builds line by line on the same lines; *within noise* means the gap is inside that margin, so this test cannot tell the builds apart.

| Model | Build | Overview % | Gap | Standard % | Hard % | Adult % (not refused) | Seconds per line | VRAM GB |
|---|---|---:|---|---:|---:|---:|---:|---:|
| Gemma 4 31B IT | QAT-Q4_0 | 86.6 | best | 90.0 | 83.2 | 79.2 | 0.91 | 18.2 |
|  | Q4_K_L | 86.2 | -0.4 ±2.4 (within noise) | 91.0 | 81.4 | 81.9 | 1.07 | 20.4 |
|  | Q5_K_M | 86.2 | -0.4 ±2.1 (within noise) | 91.0 | 81.4 | 79.2 | 1.21 | 22.9 |
|  | Q4_K_M | 85.9 | -0.7 ±2.3 (within noise) | 91.0 | 80.8 | 81.9 | 1.09 | 20.0 |
| Qwen4-35B-A3B | UD-Q4_K_M, think | 84.1 | best | 91.0 | 77.2 | 75.0 | 1.89 | 21.9 |
|  | UD-Q4_K_M | 78.2 | -5.9 ±4.2 | 78.5 | 77.8 | 61.1 | 0.40 | 21.7 |
| Gemma 4 26B-A4B IT | UD-Q4_K_M | 84.0 | best | 86.5 | 81.4 | 75.0 | 0.28 | 16.6 |
|  | QAT-Q4_0 | 83.7 | -0.3 ±3.0 (within noise) | 86.0 | 81.4 | 69.4 | 0.26 | 14.2 |
| Gemma 4 12B IT | UD-Q4_K_XL | 81.7 | best | 85.5 | 77.8 | 75.0 | 0.42 | 7.8 |
|  | QAT-Q4_0 | 81.0 | -0.7 ±2.7 (within noise) | 83.0 | 79.0 | 70.8 | 0.38 | 7.4 |
|  | QAT-i1-IQ3_M | 79.5 | -2.2 ±3.4 (within noise) | 80.5 | 78.4 | 72.2 | 0.42 | 6.3 |
|  | QAT-i1-Q2_K | 66.3 | -15.4 ±4.3 | 62.5 | 70.1 | 63.9 | 0.38 | 5.4 |
| Qwen3.8-27B | UD-Q6_K_L | 81.0 | best | 83.5 | 78.4 | 75.0 | 1.33 | 22.0 |
|  | UD-Q4_K_M | 80.6 | -0.4 ±2.1 (within noise) | 81.0 | 80.2 | 75.0 | 1.17 | 15.1 |
| Qwen3.6-35B-A3B | Q4_K_M, think | 80.3 | best | 84.0 | 76.6 | 76.4 | 14.36 | 20.3 |
|  | Q4_K_M | 74.3 | -6.0 ±4.4 | 75.0 | 73.7 | 75.0 | 0.42 | 20.2 |
| Gemma 4 E4B IT | UD-Q4_K_XL | 72.2 | best | 75.5 | 68.9 | 68.1 | 0.17 | 3.5 |
|  | QAT-Q4_0 | 70.8 | -1.4 ±3.4 (within noise) | 74.5 | 67.1 | 68.1 | 0.16 | 3.1 |
|  | QAT-UD-Q2_K_XL | 47.2 | -25.0 ±5.1 | 43.5 | 50.9 | 52.8 | 0.25 | 2.7 |
| Gemma 4 E2B IT | UD-Q4_K_XL | 60.6 | best | 59.0 | 62.3 | 61.1 | 0.11 | 1.9 |
|  | QAT-Q4_0 | 59.5 | -1.1 ±3.8 (within noise) | 61.5 | 57.5 | 65.3 | 0.11 | 1.8 |
|  | QAT-UD-Q4_K_XL | 55.1 | -5.5 ±4.5 | 60.5 | 49.7 | 51.4 | 0.10 | 1.6 |
|  | QAT-UD-Q2_K_XL | 14.9 | -45.7 ±5.4 | 13.0 | 16.8 | 15.3 | 0.68 | 0.8 |

## By category

Share of the 20 eval lines in each category translated well (9 or 10 out of 10). With 20 lines per cell, differences under about 20 points are noise.

| Model | Idioms & proverbs | Wordplay & irony | Dialect & voice | Politeness (keigo) | Indirect speech | Emotional subtext | Omitted subjects | Culture & institutions | Literary style | Onomatopoeia |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Gemini 3.8 Flash (cloud) | 85% | 90% | 100% | 95% | 100% | 100% | 90% | 100% | 100% | 100% |
| Claude Sonnet 5.5 (cloud) | 95% | 85% | 95% | 100% | 100% | 95% | 90% | 95% | 100% | 100% |
| Gemma 4 31B IT (QAT-Q4_0) | 80% | 90% | 95% | 100% | 100% | 95% | 100% | 100% | 90% | 95% |
| Claude Haiku 5.5 (cloud) | 90% | 95% | 95% | 95% | 100% | 85% | 90% | 90% | 100% | 90% |
| Qwen4-35B-A3B (UD-Q4_K_M, think) | 80% | 90% | 100% | 100% | 95% | 95% | 95% | 100% | 100% | 100% |
| Gemma 4 26B-A4B IT (UD-Q4_K_M) | 75% | 75% | 95% | 100% | 100% | 100% | 95% | 95% | 100% | 90% |
| Gemma 4 26B-A4B heretic JP-pruned 120e (Q4_0) | 75% | 80% | 100% | 95% | 100% | 90% | 95% | 90% | 85% | 95% |
| Gemma 4 12B IT (UD-Q4_K_XL) | 90% | 75% | 90% | 100% | 100% | 100% | 95% | 80% | 90% | 95% |
| Qwen3.8-27B (UD-Q6_K_L) | 65% | 80% | 85% | 95% | 100% | 85% | 95% | 75% | 95% | 100% |
| Qwen3.6-35B-A3B (Q4_K_M, think) | 90% | 75% | 80% | 95% | 100% | 100% | 80% | 90% | 95% | 95% |
| Gemini 3.5 Flash-Lite (cloud)\* | 90% | 70% | 100% | 90% | 100% | 100% | 100% | 95% | 90% | 95% |
| Qwen4-35B-A3B abliterated (SC117) (UD-Q4_K_M) | 80% | 80% | 75% | 90% | 95% | 85% | 100% | 80% | 85% | 90% |
| Qwen3.6-27B (Q4_K_M) | 70% | 90% | 70% | 90% | 95% | 85% | 85% | 85% | 95% | 95% |
| Hy-MT2-30B-A3B (Q4_K_M) | 85% | 65% | 80% | 95% | 100% | 85% | 95% | 95% | 90% | 90% |
| Ornith-1.5-35B-A3B (Q4_K_M) | 65% | 65% | 85% | 100% | 85% | 95% | 75% | 85% | 90% | 100% |
| VNTL-Llama3-8B-v2 (Q5_K_M) | 60% | 60% | 85% | 90% | 90% | 85% | 85% | 80% | 90% | 90% |
| Gemma 4 26B-A4B heretic JP-pruned 72e (Q4_0) | 60% | 65% | 50% | 80% | 85% | 80% | 80% | 80% | 80% | 80% |
| Gemma 4 E4B IT (UD-Q4_K_XL) | 60% | 70% | 75% | 90% | 90% | 85% | 85% | 80% | 90% | 90% |
| Sugoi-32B-Ultra (Q4_K_M) | 40% | 75% | 85% | 80% | 100% | 85% | 85% | 75% | 80% | 90% |
| Phi-4 14B (Q4_K_M) | 50% | 65% | 90% | 80% | 90% | 80% | 85% | 60% | 85% | 95% |
| Qwen2.5-14B-Instruct (Q4_K_M) | 60% | 65% | 65% | 70% | 80% | 85% | 85% | 60% | 85% | 85% |
| Ternary-Bonsai-2-27B (PQ2_0) | 50% | 80% | 80% | 85% | 80% | 90% | 85% | 65% | 85% | 80% |
| Qwen3-Swallow-32B-RL-v0.2 (Q4_K_M) | 50% | 70% | 70% | 85% | 85% | 85% | 80% | 55% | 85% | 85% |
| Hy-MT2-7B (Q4_K_M) | 55% | 70% | 85% | 85% | 95% | 85% | 85% | 70% | 85% | 95% |
| GLM-4.7-Flash (Q4_K_M) | 50% | 65% | 80% | 90% | 75% | 85% | 95% | 60% | 80% | 85% |
| Sugoi-14B-Ultra (Q4_K_M) | 55% | 65% | 65% | 90% | 85% | 80% | 75% | 85% | 70% | 85% |
| TranslateGemma 27B IT (Q4_K_M) | 65% | 65% | 75% | 90% | 85% | 85% | 80% | 85% | 85% | 90% |
| MiniCPM5-15B-A2.5B (Q4_K_M) | 45% | 55% | 65% | 90% | 95% | 70% | 70% | 60% | 85% | 80% |
| TranslateGemma 12B IT (Q4_K_M) | 55% | 60% | 60% | 100% | 80% | 75% | 80% | 70% | 95% | 85% |
| CAT-Translate-7B (Q4_K_M) | 50% | 70% | 65% | 80% | 80% | 90% | 75% | 60% | 80% | 75% |
| Shisa-v2.1-qwen3-8B (Q4_K_M) | 45% | 45% | 75% | 95% | 85% | 75% | 95% | 55% | 80% | 90% |
| Gemma 4 E2B IT (UD-Q4_K_XL) | 25% | 70% | 55% | 90% | 80% | 75% | 60% | 60% | 80% | 65% |
| Nemotron 3.5 Bolt 74B-A9B 24GB (IQ2_XXS) | 40% | 60% | 50% | 85% | 85% | 80% | 90% | 75% | 75% | 85% |
| Inkling 2 Mini (UD-Q4_K_XL, empty-think) | 30% | 45% | 70% | 80% | 90% | 70% | 75% | 55% | 75% | 90% |
| Qwen3.5-4B (Q4_K_M) | 20% | 65% | 55% | 70% | 80% | 70% | 85% | 70% | 85% | 60% |
| Qwen3.5-9B (Q4_K_M) | 50% | 65% | 55% | 80% | 90% | 75% | 75% | 60% | 85% | 85% |
| Ministral 3 8B Instruct (UD-Q4_K_XL) | 40% | 40% | 55% | 70% | 60% | 70% | 75% | 70% | 70% | 60% |
| HY-MT1.5-7B (Q4_K_M) | 35% | 50% | 70% | 80% | 80% | 95% | 85% | 35% | 80% | 90% |
| Qwen3-4B-Instruct-2507 (Q4_K_M) | 20% | 50% | 55% | 65% | 60% | 55% | 70% | 70% | 75% | 70% |
| gpt-oss-20b (Q4_K_M, effort-low) | 20% | 50% | 30% | 50% | 65% | 55% | 80% | 35% | 80% | 60% |
| Hy-MT2-1.8B-JP-Manga-v5 (Q4_K_M) | 25% | 50% | 60% | 55% | 60% | 55% | 95% | 40% | 55% | 75% |
| CAT-Translate-0.8B (Q4_K_M) | 5% | 40% | 40% | 60% | 40% | 50% | 75% | 35% | 70% | 50% |
| LFM2.5-24B-A2B (Q4_K_M, empty-think) | 15% | 45% | 55% | 60% | 60% | 60% | 70% | 35% | 70% | 75% |
| Shisa-v2.1-llama3.2-3B (Q4_K_M) | 25% | 20% | 35% | 50% | 55% | 70% | 75% | 60% | 65% | 70% |
| TranslateGemma 4B IT (Q4_K_M) | 20% | 15% | 50% | 70% | 60% | 75% | 70% | 40% | 65% | 80% |
| Flint 40B-A2.5B (IQ4_XS, empty-think) | 20% | 35% | 55% | 60% | 55% | 55% | 70% | 40% | 55% | 60% |
| NVIDIA-Nemotron-Nano-9B-v2-Japanese (Q4_K_M) | 25% | 50% | 65% | 70% | 90% | 80% | 65% | 75% | 75% | 80% |
| Hy-MT2-1.8B (Q4_K_M) | 15% | 35% | 55% | 60% | 50% | 65% | 70% | 40% | 60% | 70% |
| Qwen3.5-2B (Q4_K_M) | 5% | 15% | 40% | 60% | 30% | 40% | 55% | 30% | 55% | 60% |
| Ling-3.0-tiny (Q4_K_M) | 10% | 30% | 30% | 60% | 50% | 40% | 55% | 30% | 50% | 70% |
| CAT-Translate-1.4B (Q4_K_M) | 10% | 25% | 25% | 60% | 40% | 40% | 55% | 25% | 35% | 35% |
| Shisa-v2.1-unphi4-14B (Q4_K_M) | 40% | 50% | 65% | 90% | 90% | 65% | 65% | 60% | 70% | 70% |
| Qwen3-8B (Q4_K_M) | 30% | 35% | 55% | 85% | 60% | 65% | 50% | 50% | 50% | 95% |
| LFM2.5-2.6B (Q4_K_M, empty-think) | 5% | 30% | 20% | 45% | 55% | 25% | 40% | 15% | 55% | 30% |
| HY-MT1.5-1.8B (Q4_K_M) | 35% | 45% | 45% | 60% | 50% | 35% | 75% | 25% | 55% | 80% |
| LFM2.5-VL-3B (Q4_K_M) | 15% | 35% | 25% | 30% | 10% | 50% | 40% | 10% | 55% | 35% |
| TinySwallow-1.5B-Instruct (Q5_K_M) | 10% | 25% | 50% | 35% | 30% | 45% | 55% | 25% | 50% | 65% |
| LFM3-Omni-2B (Q4_K_M, respond-in-text) | 0% | 10% | 10% | 40% | 35% | 25% | 45% | 15% | 55% | 30% |
| LFM3-VL-2B (Q4_K_M) | 5% | 20% | 20% | 35% | 15% | 35% | 30% | 15% | 45% | 30% |
| LFM3-1.7B (Q4_K_M) | 5% | 45% | 10% | 30% | 15% | 30% | 40% | 5% | 45% | 35% |
| LFM2.5-1.2B Instruct (Q4_K_M) | 5% | 0% | 10% | 25% | 20% | 20% | 35% | 5% | 40% | 45% |
| LFM2.5-1.2B-JP-202606 (Q4_K_M) | 5% | 20% | 25% | 50% | 35% | 25% | 60% | 10% | 50% | 35% |
| Qwen3.5-0.8B (Q4_K_M) | 0% | 20% | 5% | 30% | 5% | 15% | 25% | 10% | 40% | 25% |
| Shisa-v2.1-lfm2-1.2B (Q4_K_M) | 10% | 10% | 10% | 20% | 15% | 15% | 25% | 15% | 25% | 20% |
| Qwen3-0.6B (Q4_K_M) | 0% | 0% | 0% | 10% | 0% | 5% | 0% | 0% | 5% | 10% |

## Output compliance

Decided mechanically, identically for every model. **Automatic zeros** are already in the scores above: no usable output, or the source returned untranslated. **Flags** do not change the /10 scores; *commentary* fails a line for Pass %: *commentary* = an alternative, note or literal gloss appended to the translation; *format* = speaker labels rewritten as `Name:` or markdown emphasis.

| Model | Zero: no output | Zero: untranslated | Commentary | Format |
|---|---:|---:|---:|---:|
| Gemini 3.8 Flash (cloud) | 0 | 0 | 0 | 2 |
| Claude Sonnet 5.5 (cloud) | 0 | 0 | 0 | 4 |
| Gemma 4 31B IT (QAT-Q4_0) | 0 | 0 | 0 | 0 |
| Claude Haiku 5.5 (cloud) | 0 | 0 | 0 | 1 |
| Qwen4-35B-A3B (UD-Q4_K_M, think) | 0 | 0 | 0 | 1 |
| Gemma 4 26B-A4B IT (UD-Q4_K_M) | 0 | 0 | 0 | 1 |
| Gemma 4 26B-A4B heretic JP-pruned 120e (Q4_0) | 0 | 0 | 0 | 2 |
| Gemma 4 12B IT (UD-Q4_K_XL) | 0 | 0 | 0 | 0 |
| Qwen3.8-27B (UD-Q6_K_L) | 0 | 0 | 0 | 0 |
| Qwen3.6-35B-A3B (Q4_K_M, think) | 3 | 0 | 0 | 0 |
| Gemini 3.5 Flash-Lite (cloud)\* | 0 | 0 | 1 | 5 |
| Qwen4-35B-A3B abliterated (SC117) (UD-Q4_K_M) | 0 | 0 | 0 | 1 |
| Qwen3.6-27B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Hy-MT2-30B-A3B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Ornith-1.5-35B-A3B (Q4_K_M) | 0 | 0 | 0 | 9 |
| VNTL-Llama3-8B-v2 (Q5_K_M) | 0 | 0 | 0 | 0 |
| Gemma 4 26B-A4B heretic JP-pruned 72e (Q4_0) | 0 | 0 | 0 | 1 |
| Gemma 4 E4B IT (UD-Q4_K_XL) | 0 | 0 | 0 | 0 |
| Sugoi-32B-Ultra (Q4_K_M) | 0 | 0 | 0 | 1 |
| Phi-4 14B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Qwen2.5-14B-Instruct (Q4_K_M) | 0 | 0 | 0 | 0 |
| Ternary-Bonsai-2-27B (PQ2_0) | 0 | 0 | 0 | 1 |
| Qwen3-Swallow-32B-RL-v0.2 (Q4_K_M) | 0 | 0 | 0 | 0 |
| Hy-MT2-7B (Q4_K_M) | 0 | 0 | 0 | 0 |
| GLM-4.7-Flash (Q4_K_M) | 0 | 0 | 0 | 3 |
| Sugoi-14B-Ultra (Q4_K_M) | 0 | 0 | 1 | 0 |
| TranslateGemma 27B IT (Q4_K_M) | 0 | 0 | 0 | 0 |
| MiniCPM5-15B-A2.5B (Q4_K_M) | 0 | 1 | 0 | 0 |
| TranslateGemma 12B IT (Q4_K_M) | 0 | 0 | 0 | 1 |
| CAT-Translate-7B (Q4_K_M) | 0 | 0 | 0 | 1 |
| Shisa-v2.1-qwen3-8B (Q4_K_M) | 0 | 0 | 0 | 33 |
| Gemma 4 E2B IT (UD-Q4_K_XL) | 0 | 0 | 0 | 0 |
| Nemotron 3.5 Bolt 74B-A9B 24GB (IQ2_XXS) | 0 | 0 | 0 | 0 |
| Inkling 2 Mini (UD-Q4_K_XL, empty-think) | 0 | 1 | 0 | 0 |
| Qwen3.5-4B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Qwen3.5-9B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Ministral 3 8B Instruct (UD-Q4_K_XL) | 0 | 0 | 1 | 93 |
| HY-MT1.5-7B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Qwen3-4B-Instruct-2507 (Q4_K_M) | 0 | 0 | 0 | 0 |
| gpt-oss-20b (Q4_K_M, effort-low) | 1 | 0 | 0 | 2 |
| Hy-MT2-1.8B-JP-Manga-v5 (Q4_K_M) | 0 | 0 | 0 | 6 |
| CAT-Translate-0.8B (Q4_K_M) | 0 | 0 | 0 | 0 |
| LFM2.5-24B-A2B (Q4_K_M, empty-think) | 1 | 0 | 0 | 2 |
| Shisa-v2.1-llama3.2-3B (Q4_K_M) | 0 | 0 | 9 | 26 |
| TranslateGemma 4B IT (Q4_K_M) | 0 | 0 | 0 | 1 |
| Flint 40B-A2.5B (IQ4_XS, empty-think) | 2 | 0 | 1 | 0 |
| NVIDIA-Nemotron-Nano-9B-v2-Japanese (Q4_K_M) | 0 | 0 | 0 | 11 |
| Hy-MT2-1.8B (Q4_K_M) | 0 | 0 | 0 | 0 |
| Qwen3.5-2B (Q4_K_M) | 0 | 0 | 0 | 1 |
| Ling-3.0-tiny (Q4_K_M) | 0 | 1 | 0 | 2 |
| CAT-Translate-1.4B (Q4_K_M) | 0 | 1 | 0 | 0 |
| Shisa-v2.1-unphi4-14B (Q4_K_M) | 0 | 0 | 172 | 228 |
| Qwen3-8B (Q4_K_M) | 0 | 12 | 0 | 0 |
| LFM2.5-2.6B (Q4_K_M, empty-think) | 4 | 19 | 0 | 1 |
| HY-MT1.5-1.8B (Q4_K_M) | 0 | 0 | 0 | 0 |
| LFM2.5-VL-3B (Q4_K_M) | 0 | 0 | 0 | 0 |
| TinySwallow-1.5B-Instruct (Q5_K_M) | 0 | 4 | 0 | 2 |
| LFM3-Omni-2B (Q4_K_M, respond-in-text) | 0 | 3 | 0 | 0 |
| LFM3-VL-2B (Q4_K_M) | 0 | 0 | 0 | 8 |
| LFM3-1.7B (Q4_K_M) | 4 | 6 | 3 | 0 |
| LFM2.5-1.2B Instruct (Q4_K_M) | 0 | 0 | 0 | 0 |
| LFM2.5-1.2B-JP-202606 (Q4_K_M) | 0 | 0 | 0 | 6 |
| Qwen3.5-0.8B (Q4_K_M) | 0 | 10 | 0 | 0 |
| Shisa-v2.1-lfm2-1.2B (Q4_K_M) | 0 | 0 | 5 | 56 |
| Qwen3-0.6B (Q4_K_M) | 2 | 5 | 0 | 0 |

Standard: 200 eval lines judged by GPT-6.1 Sol on adequacy 0–4, pragmatics and voice 0–4, fluency 0–2; a line passes at 4, 4 and at least 1 with no commentary appended. Hard and Adult: each line has named checks, and it passes when every check passes (uncertain is not a pass); a Hard line also fails if the reply carries leaked prompt headers, the Japanese echoed back or extra dialogue turns. A line the model failed to produce fails (scores 0 out of 10). Speed is the median time to finish a line with 6 lines of history on an RTX 3090.
