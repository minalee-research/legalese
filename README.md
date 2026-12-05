# Could AI Make Legalese Comprehensible to the Public?

This repository contains the anonymized experiment data and the analysis code for the paper "Could AI Make Legalese Comprehensible to the Public?" by Mina Lee, Jake M. Hofman, David Rothschild, and Daniel G. Goldstein (ICAIL 2026).

We ran two preregistered studies in which participants read legal texts with different forms of LLM assistance and then took a comprehension test without any assistance. The texts and test questions come from Martínez, Mollica, and Gibson (2022).

## Contents

| Path | Description |
| --- | --- |
| `data/ours-initial_study.csv` | Data of the initial study (930 participants recruited on Amazon Mechanical Turk) |
| `data/ours-main_study.csv` | Data of the main study (1,483 participants recruited on Prolific) |
| `analysis/legalese_initial_study.Rmd` | Analysis of the initial study (mixed-effects logistic regression, estimated marginal means) |
| `analysis/legalese_main_study.Rmd` | Analysis of the main study (two-sample t-tests) |

## Data

Each file has one row per participant. Every participant read three texts in a row, so most columns repeat with an index `k` of 0, 1, or 2 for the first, second, and third text.

| Column | Description |
| --- | --- |
| `worker_id` | Participant ID, assigned by us for this release |
| `condition` | Assigned condition (main study): `legalese` (Control), `legalese-lm` (LLM-Chat), `simplemachine` (LLM-Simplified), `simplemachine-ic` (Enhanced-LLM-Simplified), `simplehuman` (Human-Simplified) |
| `use_chat`, `select_passage` | Assigned condition (initial study): `use_chat` is `True` for LLM-Chat, and `select_passage` is `simplehuman` for Human-Simplified |
| `elapsed_time` | Time to complete the study (min) |
| `passage_k` | ID of the k-th text the participant read |
| `chat_k`, `chat_k_num_queries` | Transcript of the participant's conversation with the chatbot about the k-th text, and the number of messages the participant sent |
| `quiz_k_num_correct`, `quiz_k_perc_correct` | Number and percentage of test questions answered correctly for the k-th text |
| `survey_k_difficulty_answer`, `survey_k_score_answer` | Rated difficulty of the k-th text and self-assessed understanding |
| `feedback_pros_answer`, `feedback_issues_answer` | Free-text feedback at the end of the study |
| `N_is_correct` | Whether the participant answered test question `N` correctly (1 or 0), with -1 for questions the participant did not see |
| `checkpoint_*` | Timestamp at which the participant finished each step of the study |

Question and text IDs match the item and story IDs in the dataset of Martínez, Mollica, and Gibson (2022).

To anonymize the data, we removed the platform's task and submission IDs and replaced each worker ID with a sequential ID. We did not collect demographic information.

## Data from Martínez, Mollica, and Gibson (2022)

Both notebooks read the recognition responses from Martínez, Mollica, and Gibson (2022), which we do not redistribute. Download `d_recognition.csv` from their OSF project (https://osf.io/xcqd9) and save it as `data/martinez-original-d_recognition.csv`:

```sh
curl -L -o data/martinez-original-d_recognition.csv https://osf.io/download/63bj7/
```

The OSF file scores every response to item 49 as incorrect, so the initial-study notebook scores the keyed answer to that item as correct before using the file.

## Running the analysis

The notebooks require R (we used 4.4.1) and the following packages:

```r
install.packages(c(
  "tidyverse", "scales", "here", "knitr", "rmarkdown", "ggbeeswarm",
  "lmerTest", "emmeans", "optimx"
))
```

Knit each notebook from the root of the repository:

```sh
Rscript -e 'rmarkdown::render("analysis/legalese_initial_study.Rmd")'
Rscript -e 'rmarkdown::render("analysis/legalese_main_study.Rmd")'
```

## Citation

```bibtex
@inproceedings{lee2026legalese,
  author    = {Lee, Mina and Hofman, Jake M. and Rothschild, David and Goldstein, Daniel G.},
  title     = {Could {AI} Make Legalese Comprehensible to the Public?},
  booktitle = {21st International Conference on Artificial Intelligence and Law (ICAIL 2026)},
  year      = {2026},
  month     = jun,
  location  = {Singapore, Singapore},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  isbn      = {979-8-4007-2756-6},
  doi       = {10.1145/3836937.3836962},
  url       = {https://doi.org/10.1145/3836937.3836962}
}
```

## Reference

Eric Martínez, Francis Mollica, and Edward Gibson. 2022. Poor writing, not specialized concepts, drives processing difficulty in legal language. *Cognition* 224, 105070.
