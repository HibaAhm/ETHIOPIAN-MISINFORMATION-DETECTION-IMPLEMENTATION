# Repository Audit

**Audit date:** 24 December 2026  
**Working directory:** local clone of `ETHIOPIAN-MISINFORMATION-DETECTION-IMPLEMENTATION`  
**Phase:** Phase 1 only. No models were trained, no tokenizers were trained, no datasets were downloaded, and no application code was implemented.  
**Preservation:** Existing files, notebooks, datasets, experiments, and reports were left unchanged. This audit created new reports only.

This audit distinguishes planned work, existing research artifacts, executed notebook runs, and locally available trained models. A notebook output is not treated as a locally available deployed model.

---

## 1. Git state

| Item | Observed state |
|---|---|
| Current branch | `main` |
| Commits | None. Git reports that `main` does not have any commits yet. |
| Tracked files | None |
| Working tree | Untracked project files only |
| Remote | `origin` → `https://github.com/HibaAhm/ETHIOPIAN-MISINFORMATION-DETECTION-IMPLEMENTATION.git` |
| Stash | Empty |
| Original repository | Not modified. This working tree is a separate local copy. |

### Implementation branch

The requested `implementation-phase` branch was **not** created.

Branch creation is unsafe in the current state because the repository has no commits. Creating or renaming a branch now would change Git state before the team has reviewed the audit, and the first-operation instructions also prohibit staging, committing, or pushing. Untracked files were preserved. No stash, reset, clean, add, commit, or push was performed.

---

## 2. Existing architecture

The repository is a research workspace with placeholder application folders. It is not yet an end-to-end detection system.

```
.
├── app/backend/          placeholder only
├── app/frontend/         placeholder only
├── data/                 local datasets, currently gitignored except README/.gitkeep
├── deployment/           placeholder only
├── experiments/          tokenizer and baseline result folders
├── notebooks/            Colab research notebooks
├── reports/              collection, quality, tokenization, and audit reports
├── src/                  three Python modules
├── tests/                placeholder only
├── .gitignore
├── README.md             two-line description
└── requirements.txt      empty
```

### Actual Python implementations

| File | Status | What it actually does |
|---|---|---|
| `src/preprocessing/amharic_normalization.py` | Implemented | Whitespace-only Amharic normalization. Does not perform Fidel homophone mapping. |
| `src/data_collection/download_afrisenti_amharic.py` | Implemented, not executed in this audit | Downloads pinned AfriSenti Amharic splits from Hugging Face. |
| `src/tokenization/evaluate_existing_amharic_tokenizers.py` | Implemented, not executed in this audit | Loads existing tokenizer JSON files and writes aggregate metrics plus tweet-containing tokenized CSVs. |

No training scripts, model-loading services, API code, frontend code, tests, or deployment configuration were found.

---

## 3. Status of the six intended tasks

| Task | Dataset locally available | Preprocessing / tokenization | Classifier trained and available locally | Evaluation artifacts | Application support |
|---|---|---|---|---|---|
| Amharic sentiment | Tweet files are **not** present locally. Documentation describes AfriSenti Amharic, 9,480 records. | Whitespace policy and custom BPE/WordPiece experiments exist. Tokenizer JSON files exist locally and are gitignored. | Baseline **metrics** exist. No saved TF-IDF/Logistic Regression model file was found. No transformer classifier was found. | Validation metrics and confusion matrix exist. | No |
| Afaan Oromoo sentiment | Processed leakage-controlled splits exist locally: 7,895 / 964 / 969. Provenance is **not verified** in this phase. | Stage 2 normalization, Qubee normalization, and custom BPE experiments exist locally. | No classifier found. | Tokenizer evaluation CSVs only. | No |
| Amharic hate speech | No local dataset files. Notebooks and a DOCX report refer to Hugging Face `uhhlt/amharichatespeechranlp`. | Preprocessing notebook exists. No local tokenizer artifacts. | No | Quality findings exist only in a DOCX report. | No |
| Afaan Oromoo hate speech | No local dataset files. Reports cite Mendeley DOI `10.17632/r2vwjw5rbx.1`. | Preprocessing notebook, handover DOCX, and BPE tokenizer artifacts exist. | No | Aggregate tokenizer and quality CSVs exist. | No |
| Amharic fake news | Raw and processed Excel/CSV files exist locally. | Preprocessing, Fidel normalization, BPE, and WordPiece work exist. | Notebook records a Colab AfroXLMR fine-tuning run. **No checkpoint is present in this repository.** | Notebook contains test metrics. No standalone evaluation report or saved local model. | No |
| Afaan Oromoo fake news | No local Fake/Real dataset found. | No | No | No | No |

No task currently meets the full definition of implemented: verified dataset, training, evaluation, and application functionality.

---

## 4. Completed, partial, and missing work

### Completed or substantially executed research work

- Amharic sentiment data documentation, license review, whitespace normalization policy, and quality reports.
- Amharic sentiment custom tokenizer experiments: BPE and WordPiece at 8K/12K/16K, plus pretrained tokenizer comparison metrics.
- Amharic sentiment TF-IDF/Logistic Regression baseline **results**.
- Afaan Oromoo sentiment processed splits, normalization notes, Qubee notes, and custom BPE tokenizer experiments.
- Amharic fake-news preprocessing, Fidel normalization, custom tokenizer comparison, and a Colab AfroXLMR training notebook.
- Afaan Oromoo hate-speech preprocessing documentation and an 8K BPE tokenizer with aggregate evaluation.
- Hate-speech collection and quality assessment documentation.

### Partially completed work

- Tokenizer-only work exists for several tasks. Tokenizers are not classifiers.
- Amharic fake-news transformer training appears to have been executed in Colab, but the saved model is not in this repository and the experiment is not packaged as a reproducible local training pipeline.
- Fidel homophone normalization exists in a notebook, not in reusable `src/` code.
- Afaan Oromoo Qubee normalization exists as local data notes and derived files, not as reusable `src/` code.
- Code-switching is mentioned in the README and in preservation notes, but there is no identification, annotation, or evaluation pipeline.

### Missing functionality

- Reusable data loaders and validation modules.
- Hate-speech datasets in the local working tree.
- Amharic sentiment tweet files in the local working tree.
- Verified Afaan Oromoo sentiment provenance.
- Afaan Oromoo fake-news Fake/Real dataset.
- Classical baselines for tasks other than Amharic sentiment.
- Local transformer training scripts, configs, logs, and checkpoints.
- MLM adaptation.
- PEFT / LoRA.
- Held-out test evaluation reports for most tasks.
- Code-switching evaluation.
- SHAP or LIME explainability.
- FastAPI backend.
- Streamlit or Gradio frontend.
- Automated tests.
- Deployment configuration.
- Complete README and dependency list.

---

## 5. Dataset and preprocessing inventory

Local dataset files are present and currently excluded by `.gitignore` through `data/**`.

### Amharic sentiment

- Documented source: AfriSenti, `masakhane/afrisenti`, configuration `amh`.
- Documented split sizes: train 5,984; validation 1,497; test 1,999.
- Local raw/processed tweet CSVs or TSVs: **not found**.
- Download script exists: `src/data_collection/download_afrisenti_amharic.py`.
- License status in project reports: conflicting CC-BY-NC-SA-2.0 and CC BY 4.0 declarations; redistribution unresolved.
- Existing normalization policy preserves mixed-language text and does not apply Fidel homophone folding.

### Afaan Oromoo sentiment

Local directory: `data/processed/sentiment/afaan_oromoo/afaan_oromo_sentiment_leakage_controlled/`

| Split | Records | Negative | Neutral | Positive |
|---|---:|---:|---:|---:|
| Train | 7,895 | 2,645 | 2,661 | 2,589 |
| Validation | 964 | 324 | 329 | 311 |
| Test | 969 | 322 | 331 | 316 |
| Total | 9,828 |  |  |  |

Columns: `Comment_ID`, `Text`, `Sentiment`, `label`.

A Phase 1 leakage check on these processed files found:

- No shared `Comment_ID` across train, validation, and test.
- No exact `Text` overlap across those three splits.

This does **not** verify provenance. The collection DOCX describes an official AfriSenti Afaan Oromoo training file as empty or unavailable, and separately describes an alternative 10,005-record Afaan Oromoo sentiment corpus. The local processed training file has 7,895 rows. These processed files must not be treated as official AfriSenti training data until Phase 3 provenance work is completed. If provenance cannot be verified, the data is unsuitable for verified training.

Stage 2 notes say URLs and HTML were removed, while English and other code-switching were retained. Stage 3 notes say earlier tokenizers were trained before normalized files were finalized.

### Amharic fake news

| File | Observed size / shape |
|---|---|
| `data/raw/misinformation/amharic/Merged _Fakenews_Data (1).xlsx` | 8,630 data rows; columns `Actual_Post`, `Label` |
| Processed Excel files | 8,202 data rows after later cleaning |
| `amharic_fidel_train.csv` | 6,559 rows; Real 3,398; Fake 3,161 |
| `amharic_fidel_validation.csv` | 1,639 rows; Real 833; Fake 806 |

The Fidel CSVs contain original posts, cleaned variants, URLs, hashtags, mentions, tokens, and Fidel-normalized text. No local test CSV was found for the Fidel split. The earlier AfroXLMR notebook used a different random split of 5,738 / 1,230 / 1,230 on whitespace-cleaned text.

The source, license, collection procedure, and annotation procedure for this fake-news dataset are not established by a dedicated local license review.

### Hate speech

No hate-speech CSV or Excel files are present under `data/`. Notebooks and reports refer to Google Drive copies. Local experiment folders contain Afaan Oromoo tokenizer artifacts and aggregate quality reports, but not the underlying message files.

### Afaan Oromoo fake news

No local dataset, notebook, or experiment was found.

### Code-switched folders

`data/processed/*/code_switched/` contain only `.gitkeep` placeholders. No code-switched dataset is present.

---

## 6. Tokenizer and model status

### Custom tokenizers found

| Artifact | Task | Status |
|---|---|---|
| Amharic sentiment BPE 8K/12K/16K JSON | Sentiment tokenization | Present locally, gitignored |
| Amharic sentiment WordPiece initial and whitespace-split JSON | Sentiment tokenization | Present locally, gitignored |
| Afaan Oromoo hate-speech BPE 8K JSON | Hate-speech tokenization | Present and currently visible to Git |
| Amharic fake-news Fidel BPE 8K and WordPiece 8K JSON | Fake-news tokenization | Present and currently visible to Git |
| Afaan Oromoo sentiment BPE JSON files, including Qubee variants | Sentiment tokenization | Present locally under `data/`, gitignored |

These files are tokenizer vocabularies. They are not fine-tuned classifiers.

### Pretrained models

- The Amharic sentiment Stage 3 report states that XLM-RoBERTa and AfriBERTa **tokenizers** were compared, without downloading model weights or fine-tuning.
- The fake-news notebook loaded `Davlan/afro-xlmr-base` and recorded a classification fine-tuning run.
- No local pretrained or fine-tuned weight files (`.bin`, `.safetensors`, `.pt`, `.ckpt`) were found.

### Amharic sentiment baseline verification

The previously reported figures match the files:

| Source | Accuracy | Macro-F1 | Weighted-F1 |
|---|---:|---:|---:|
| `amharic_baseline_classification_report.json` | 0.5651302605210421 → 56.51% | 0.5424639913566209 → 54.25% | 0.5636403831321424 → 56.36% |
| `amharic_baseline_validation_summary.csv` | same | same | same |
| Stage 3 tokenizer report | 56.51% | 54.25% | 56.36% |

Confusion matrix on 1,497 validation examples:

| Actual \ Predicted | Negative | Neutral | Positive |
|---|---:|---:|---:|
| Negative | 168 | 192 | 28 |
| Neutral | 172 | 497 | 107 |
| Positive | 30 | 122 | 181 |

Correct predictions: 846 / 1,497 = 56.51%. These result files were not overwritten.

Limitations of the baseline evidence:

- No training script is present in `src/` or `experiments/`.
- No saved vectorizer or classifier file is present.
- The tweet files used for training are not present locally.
- The metrics are validation metrics, not a documented held-out test evaluation.

### Amharic fake-news notebook training evidence

`notebooks/03_amharic_fake_news_tokenization.ipynb` contains a Colab AfroXLMR sequence-classification run:

- Model: `Davlan/afro-xlmr-base`
- Split recorded in the notebook: 5,738 train / 1,230 validation / 1,230 test
- Input text: `Whitespace_Clean_Post`
- Notebook test output: accuracy 0.9797, macro precision 0.9807, macro recall 0.9791, macro F1 0.9796
- Notebook confusion matrix: `[[572, 23], [2, 633]]`
- Notebook states that the model was saved to Google Drive, not into this repository

This is notebook evidence of an executed Colab run. It is **not** a locally available, independently reproduced, or deployable model. The later Fidel train/validation split is a different dataset partition. These notebook metrics must not be copied into application claims until the experiment is reproduced, leakage-checked, and documented.

No MLM adaptation or PEFT experiment was found.

---

## 7. Evaluation, explainability, application, and deployment

| Component | Status |
|---|---|
| Classification evaluation | Partial. Amharic sentiment baseline metrics exist. Fake-news metrics exist only as notebook outputs. Other tasks have tokenizer metrics only. |
| Explainability | Not implemented. `src/explainability/` is a placeholder. No SHAP or LIME outputs found. |
| Backend | Not implemented. `app/backend/` contains only `.gitkeep`. |
| Frontend | Not implemented. `app/frontend/` contains only `.gitkeep`. |
| Tests | Not implemented. `tests/` contains only `.gitkeep`. |
| Deployment | Not implemented. `deployment/` contains only `.gitkeep`. |
| Dependencies | `requirements.txt` is empty. |
| README | Minimal. Does not document datasets, licenses, results, or run instructions. |

---

## 8. Code-switching readiness

Current status: **not ready**.

Evidence found:

- README mentions code-switched text.
- Amharic sentiment normalization policy preserves Latin and mixed-language content.
- Afaan Oromoo Stage 2 notes say English and other code-switching were retained, while URLs were removed.
- Folder placeholders exist for code-switched experiments and data.
- No code-switched labeled dataset is present.
- No language-identification or code-switching annotation procedure is implemented.
- No model has been evaluated on representative code-switched examples.

Phase 1 script co-occurrence counts, which are **not** code-switching labels:

- Afaan Oromoo sentiment processed splits are almost entirely Latin-script. Mixed Ethiopic-Latin records: train 7, validation 1, test 2.
- Amharic fake-news Fidel CSVs contain many records with both Ethiopic and Latin characters: train 4,900 / 6,559; validation 1,240 / 1,639. Latin characters may be English words, URLs, hashtags, names, or abbreviations. These records must not be automatically labeled as code-switched.

The system currently has no mechanism to distinguish single-language text from Amharic-English or Afaan Oromoo-English code-switching.

---

## 9. Data collection status

| Capability | Status |
|---|---|
| AfriSenti Amharic download script | Present |
| BeautifulSoup scraping | Not present |
| Scrapy crawling | Not present |
| Telethon collection | Not present |
| EthioNLP collection scripts | Not present |
| Documented collection reports | Present for Amharic sentiment and, in DOCX form, for several other datasets |

No scraping or downloading was performed during this audit.

---

## 10. Inconsistencies and broken or incomplete components

1. The Git repository has no commits, so there is no recoverable project history in this working copy.
2. `requirements.txt` is empty, but notebooks and scripts import pandas, tokenizers, transformers, and other packages.
3. Two hate-speech tokenizer notebooks are named `03_Amharic_Hate_Speech_Tokenizer (1).ipynb`, including the copy stored under `experiments/hate_speech/amharic/`. The inspected source of both files is an Afaan Oromoo workflow.
4. Amharic sentiment documentation describes local tweet files that are not present in this working tree.
5. Hate-speech notebooks refer to Drive datasets that are not present locally.
6. Afaan Oromoo sentiment processed training data exists, but official AfriSenti Afaan Oromoo training availability was previously documented as missing. Provenance is unresolved.
7. Afaan Oromoo sentiment Stage 3 exists in three directories: `Stage_3_Tokenization`, `Stage_3_Tokenization_Final`, and `Stage_3_Tokenization_Qubee_Final`. The first evaluation CSV still shows non-zero unknown-token rates; the later files report 0%.
8. Amharic fake-news experiments use at least two different splits: a random 70/15/15 split in the AfroXLMR notebook, and a later Fidel group split of 6,559 / 1,639 with no local test file.
9. Fidel homophone mapping was applied in the fake-news notebook, including later corrections to the mapping. The reusable Amharic sentiment normalizer does not apply that mapping. Linguistic consequences are not fully documented in `src/`.
10. Quality CSVs disagree: `afaan_oromoo_hate_speech_quality_report.csv` reports 19,183 unique texts; `afaan_oromoo_final_quality_statistics.csv` reports 19,182.
11. Stage 3 sentiment reports say tokenizer JSON files are part of the version-control contribution, but `.gitignore` currently excludes the Amharic sentiment tokenizer JSON files.
12. `src/tokenization/evaluate_existing_amharic_tokenizers.py` expects tokenizer paths that do not match the current local directory layout.

---

## 11. Licensing and privacy risks

- AfriSenti Amharic license remains unresolved in the project license review.
- Amharic fake-news dataset license and provenance are not established by a dedicated review.
- Afaan Oromoo sentiment processed files contain comment text and IDs; provenance and license are unverified.
- Hate-speech reports cite a CC BY 4.0 Afaan Oromoo Mendeley dataset, but the underlying local files are absent and privacy review of Facebook posts is still required.
- Amharic hate-speech dataset license is not stated in `HateSpeech.docx`.
- Notebooks contain social-media text, usernames, URLs, Colab personal names, and Google user IDs.
- Tokenizer vocabularies can retain dataset-derived strings, including URLs.
- `.gitignore` currently protects `data/**` and several derived artifacts. That protection must be preserved.

A previous publication-safety report is preserved at `reports/PUBLICATION_SAFETY_AUDIT.md`. An updated Phase 1 publication review is recorded separately so the earlier report is not overwritten.

---

## 12. Recommended implementation order

1. Team review of this audit, the publication-safety findings, and the roadmap.
2. Create a safe Git baseline only after explicit approval, without weakening `.gitignore`.
3. Phase 3 dataset verification and provenance, including Afaan Oromoo sentiment origin.
4. Phase 4 Afaan Oromoo fake-news dataset investigation. Do not train that task without verified Fake/Real data.
5. Reusable loaders, validation, Fidel/Qubee normalization, and code-switching preservation, with tests.
6. Tokenizer comparison using existing artifacts before any new tokenizer training.
7. Train only tasks with verified suitable data. Preserve the existing Amharic sentiment baseline.
8. Evaluate on untouched test sets, including a separate code-switching analysis where data exist.
9. Implement FastAPI and frontend only for models that actually exist.
10. Add tests, documentation, and deployment preparation. Do not claim deployment until it is tested.

Do not begin large implementation work until the project team reviews and approves this Phase 1 package.
