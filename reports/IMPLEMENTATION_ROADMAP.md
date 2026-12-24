# Implementation Roadmap

**Date:** 24 December 2026  
**Basis:** `reports/REPOSITORY_AUDIT.md` and the Phase 1 publication-safety review  
**Status:** Planning document only. No implementation, training, scraping, or deployment was started.

This roadmap preserves existing research artifacts. Later phases must not overwrite tokenizer files, baseline metrics, notebooks, datasets, or reports. New results should be written as new files.

---

## 1. Current position

The project has substantial data-preparation and tokenization research, one verified Amharic sentiment baseline result table, and notebook evidence of an Amharic fake-news transformer run. It does not yet have a complete six-task system.

| Area | Current status |
|---|---|
| Repository history | No commits yet; all project files are untracked |
| Application | Placeholders only |
| Tests and deployment | Placeholders only |
| Code-switching | Required, not implemented |
| Afaan Oromoo fake news | No verified Fake/Real dataset |
| Afaan Oromoo sentiment training | Blocked until provenance is verified |
| Local trained model files | None found |

Phase 1 is complete only after team review. Later phases must not start automatically.

---

## 2. Gate before any later phase

The team should review and approve:

1. `reports/REPOSITORY_AUDIT.md`
2. `reports/PUBLICATION_SAFETY_AUDIT.md` (preserved earlier audit)
3. `reports/PUBLICATION_SAFETY_AUDIT_v2.md` (Phase 1 expanded review)
4. This roadmap

Until that review:

- Do not train models or tokenizers.
- Do not download or scrape datasets.
- Do not implement backend or frontend code.
- Do not stage, commit, or push.
- Do not weaken `.gitignore`.

The `implementation-phase` branch should be created only after the repository has a safe first commit, or after the team explicitly approves another Git procedure. The current repository has no commits, so branch creation was deferred.

---

## 3. Recommended phase order

### Phase 2 — Publication safety

Already started. Keep restricted data, notebook outputs with social-media text, tokenizer vocabularies, and unverified derived artifacts out of the public repository.

Immediate publication blockers:

- Fake-news notebooks with embedded posts and, in one notebook, training outputs.
- Hate-speech and AfriSenti notebooks that can display social-media text and contain personal Colab metadata.
- Misinformation tokenizer JSON files.
- Collection DOCX that quotes dataset messages.
- All local `data/**` files containing message text.

### Phase 3 — Data verification and provenance

Verify every locally available dataset before any training.

Priority investigations:

1. Locate or document the missing local Amharic sentiment tweet files. Do not download until license and terms are reviewed.
2. Determine the origin of the Afaan Oromoo sentiment processed splits of 7,895 / 964 / 969. Do not treat them as official AfriSenti training data without evidence.
3. Confirm whether hate-speech datasets can be restored locally from authorized copies. They are currently absent from `data/`.
4. Establish source, license, collection, and annotation information for the Amharic fake-news files.
5. Measure code-switching with a documented method. Do not treat Latin characters, numbers, or proper nouns as automatic code-switching.
6. Write dataset reports under `reports/data_collection_and_preparation/`.

No training in this phase.

### Phase 4 — Afaan Oromoo fake-news dataset investigation

Investigate whether a suitable Fake/Real dataset exists. Required starting points include the Zenodo rumor dataset, the cited Afan Oromo fake-news paper, and MultiFactCheck.

Rules:

- Do not convert Rumor/Non-Rumor into Fake/Real.
- If no verified dataset exists, propose collection and human annotation. Do not fabricate labels.
- Keep Unverified records out of binary training.
- Do not train an Afaan Oromoo fake-news classifier in this phase.

Deliverable: `reports/data_collection_and_preparation/AFAAN_OROMOO_FAKE_NEWS_DATASET_AUDIT.md`

Network access will be required for source verification. If the network is unavailable, that limitation must be recorded rather than replaced with assumed findings.

### Phase 5 — Reusable loaders and preprocessing

Start only after dataset audits are reviewed.

Build on existing code:

- Keep `normalize_amharic_text()` as the conservative whitespace policy for Amharic sentiment unless a reviewed change is approved.
- Move reviewed Fidel and Qubee procedures into documented modules without silently changing existing derived datasets.
- Preserve original text and write normalized text to separate fields.
- Preserve English words, mixed script, names, numbers, punctuation, and emojis.
- Add tests with temporary synthetic examples, not restricted real posts.

Do not modify original datasets.

### Phase 6 — Tokenization and model adaptation

Preserve existing tokenizer experiments.

- Compare existing custom BPE/WordPiece artifacts with XLM-RoBERTa, AfriBERTa, and other suitable pretrained tokenizers.
- Train a new tokenizer only with permitted training data and a documented reason.
- Do not publish vocabulary files that expose restricted text.
- Investigate MLM or PEFT only after data permission, compute, and evaluation plans are clear.
- Record adaptation status separately from classifier fine-tuning.

### Phase 7 — Model training

Train only tasks with verified suitable data.

| Task | Training gate |
|---|---|
| Amharic sentiment | Requires local verified AfriSenti files or an approved equivalent, plus license decision |
| Amharic hate speech | Requires local verified dataset and license/privacy review |
| Afaan Oromoo hate speech | Requires local verified dataset and license/privacy review |
| Amharic fake news | Requires provenance/license review and a leakage-safe split; existing notebook metrics are not sufficient by themselves |
| Afaan Oromoo sentiment | Blocked until provenance is verified |
| Afaan Oromoo fake news | Blocked until a verified Fake/Real dataset exists |

Preserve the existing Amharic sentiment baseline metrics. Add new classical baselines as new experiments. Do not claim a model is trained unless training actually completes and artifacts are recorded.

### Phase 8 — Evaluation and explainability

- Evaluate only successfully trained models on an untouched test set.
- Compare new Amharic sentiment results with the existing baseline only on a valid comparable split.
- Report code-switching performance separately, or document that representative labeled examples are insufficient.
- Use SHAP or LIME only where technically appropriate, and only with permitted examples.
- Use BLEU, ROUGE, and chrF++ only if a generation or text-comparison task is actually implemented.
- Write metrics from executed evaluation code only.

### Phase 9 and Phase 10 — Backend and frontend

Implement FastAPI and Streamlit or Gradio only after at least one real model is available locally.

Rules:

- Enable only language/task combinations with a real trained model.
- Never use an Amharic model for Afaan Oromoo predictions.
- Return a clear unavailable-model error for Afaan Oromoo fake news until a verified model exists.
- Allow mixed-language input, and state clearly when code-switching performance has not been evaluated.
- Warn that a fake-news prediction is not proof that a claim is true.

### Phase 11 and Phase 12 — Tests, documentation, deployment

- Add pytest coverage with temporary test data.
- Fill `requirements.txt` with only necessary dependencies.
- Expand the README so completed, partial, blocked, and planned work are distinguished.
- Prepare deployment configuration without credentials or unapproved weights.
- Do not claim deployment until it has succeeded and been tested.

### Final phase — Defense preparation

Create `reports/PROJECT_DEFENSE_GUIDE.md` only after implementation status is known. Defense answers must reflect actual results, including blocked tasks and dataset limitations.

---

## 4. Preservation rules for later work

- Do not modify the original repository.
- Do not delete or overwrite existing notebooks, datasets, tokenizer files, baseline metrics, or reports.
- Do not commit raw datasets, restricted social-media text, credentials, or unapproved model artifacts.
- Do not weaken `.gitignore`.
- Create new report versions instead of destroying earlier findings.
- Stop at the end of each later phase for review.

---

## 5. Immediate next step

Wait for the project team to review the Phase 1 reports. The next approved operation should be Phase 3 dataset verification, together with any remaining publication-safety decisions. Implementation, training, scraping, and application work remain out of scope until that review is complete.
