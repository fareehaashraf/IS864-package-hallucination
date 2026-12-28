# Package Hallucinations in Small Code LLMs Under Multilingual Prompts

Course project, IS-864 AI in Information Security, NUST, December 2026.
Fareeha Ashraf and Alina Javaid

AI models sometimes suggest Python packages that do not exist. An attacker can register such a name on PyPI and put harmful code in it ("slopsquatting"). We tested whether this happens more often when the question is written in **Urdu** or **Roman Urdu** instead of English, and we tested two simple defences.

300 questions x 3 language forms x 4 models x 3 runs = **10,800 answers**.

## Main results

Answers with at least one fake package (%):

| Model | English | Urdu | Roman Urdu |
|---|---|---|---|
| CodeLlama 7B | 5.1 | 13.9 | 17.9 |
| DeepSeek-Coder 6.7B | 1.6 | 6.7 | 6.9 |
| Qwen2.5-Coder 1.5B | 3.0 | 5.1 | 4.1 |
| Qwen2.5-Coder 7B | 1.6 | 2.8 | 2.0 |

The increases are statistically significant for CodeLlama and DeepSeek, but not for the two Qwen models.

Defences (all languages together, before -> after):

| Model | PyPI check with retry | Self-check |
|---|---|---|
| CodeLlama 7B | 12.3 -> 4.2 | 12.3 -> 15.4 |
| DeepSeek-Coder 6.7B | 4.9 -> 0.4 | 4.8 -> 6.1 |
| Qwen2.5-Coder 1.5B | 4.0 -> 0.4 | 4.0 -> 4.1 |
| Qwen2.5-Coder 7B | 2.8 -> 0.0 | 2.8 -> 2.0 |

Not every defence has three runs: CodeLlama has all three; the DeepSeek self-check has three runs without run 3 in Urdu; everything else uses run 1.

## User guide

You need a Google account. You do not need to install anything.

### A. Check our results (no GPU)

1. Download this repository (green button **Code > Download ZIP**) and extract it.
2. Upload the folder `IS864_Project` to **My Drive** in Google Drive. The folders `data`, `prompts`, `outputs`, `results` and `human_check` must be directly inside it.
3. Open <https://colab.research.google.com>, choose **File > Upload notebook** and upload `notebooks/01_setup.ipynb`. Choose **Runtime > Run all** and allow access to Google Drive. It unpacks our PyPI list and ends with `SETUP DONE`.
4. Do the same with `notebooks/08_analysis_v3.ipynb`. The end of the output is `FINAL ANALYSIS DONE`.
5. Then run `notebooks/09_defence_analysis_v2.ipynb`. The end is `DEFENCE ANALYSIS DONE`.
6. Then run `notebooks/10_human_check.ipynb`. The end is `HUMAN CHECK DONE`.

The tables appear on the screen and are saved in `IS864_Project/results`.

### B. Make new answers (T4 GPU, several hours)

1. Make a folder `IS864_Project` in My Drive with our folder `prompts` and an **empty** text file `outputs/baseline.jsonl`.
2. Run `notebooks/01_setup.ipynb`. It downloads the newest PyPI list. To use our list of 23 December 2026, copy our folder `data` first.
3. Open `notebooks/07_final_run_v3.ipynb`, choose **Runtime > Change runtime type > T4 GPU**, then **Run all**. Every answer is saved in Drive. If Colab stops, run it again and it continues.
4. Run notebooks 08 and 09 as in part A.

The models use random sampling, and library versions change, so new numbers will be close to ours but not the same. We did not repeat the whole study from zero with part B.

## Files

| Path | Content |
|---|---|
| `notebooks/01_setup.ipynb` | folders and PyPI list |
| `notebooks/07_final_run_v3.ipynb` | baseline answers and both defences (GPU) |
| `notebooks/08_analysis_v3.ipynb` | parser, rates, confidence intervals, language tests |
| `notebooks/09_defence_analysis_v2.ipynb` | effect and cost of the defences |
| `notebooks/10_human_check.ipynb` | check by hand of translations and parser |
| `notebooks/earlier_steps/` | code of the first steps, kept as a record |
| `IS864_Project/data/` | 975,567 PyPI names of 23 December 2026 (zip; `01_setup` unpacks it) |
| `IS864_Project/prompts/prompts_final.csv` | the 300 questions in three forms, with source link and licence |
| `IS864_Project/prompts/prompts_review.csv` | translations before 5 questions were corrected |
| `IS864_Project/prompts/prompts_excluded.csv` | removed questions with the reason |
| `IS864_Project/prompts/human_sample.csv` | random sample of 30 questions read by a person |
| `IS864_Project/human_check/` | marks of the two authors, the page they used, and the key that links each item to its answer |
| `IS864_Project/outputs/` | all model answers (`baseline`, `selfcheck`, `retry`) and settings (`config`) |
| `IS864_Project/results/` | result tables (`v2_*` baseline, `v3_*` defences). Two large tables with one line per answer are not included; notebooks 08 and 09 make them again |

## Notes

- The translations were first written by an AI assistant (Claude). Two people checked a sample by hand: 100 of the 300 questions, 30 of them twice. The code was also written with the help of this assistant.
- A "fake" name means that it was not on PyPI in December 2026. **Do not install packages from the fake-name lists.** Someone may have registered them since then.
- We did not upload anything to PyPI.
- The question titles come from Stack Overflow under CC BY-SA. The link and, where Stack Overflow gave it, the licence are in the CSV files. Our translations of them are shared under CC BY-SA 4.0.