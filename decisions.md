# Decisions

This file is the history of the project. Append an entry when a choice changes the work: the quantity, the data, the split, the model, the loss, or the action. Leave old entries in place. A later entry can reverse an earlier one. If a result depends on a random draw, record the seed under Why. The split entry records the cutoff date, or the seed and the fraction. The pull request that merges the code names this entry.

## 2026-11-11: dataset — UCI Spambase

- Decision. Use the UCI Spambase dataset (4,601 emails, 57 content features, CC BY 4.0) to predict P(spam) for an email provider's block/deliver decision.
- Why. Pre-extracted numeric features (no NLP pipeline needed), small enough to iterate on quickly before the 18 November checkpoint, and license permits republishing on the `data` release.
- Alternative. Raw Nazario phishing corpus + SpamAssassin ham, which is closer to "phishing" specifically but requires building a feature pipeline from scratch.
- Revisit. If time allows after the baseline, extend with a modern phishing-specific feature set (see Limits in `analysis.ipynb`).

## 2026-11-11: split — stratified random, seed 0

- Decision. 80/20 train/test split, stratified on the spam label, `random_state=0`.
- Why. The data carries no per-email timestamp finer than "circa 1999," so there is no later time period to hold out by date; a random split is the only option. Stratifying keeps the ~39.4% spam rate roughly equal in both halves.
- Alternative. A plain (non-stratified) random split; rejected since it risks an unlucky draw shifting the class balance on the smaller test set.
- Revisit. If a timestamped or multi-source version of the data turns up, switch to a time-based or source-based split instead.

## 2026-11-11: loss — asymmetric cost, false negative = 5x false positive

- Decision. Score the decision (block vs. deliver) with cost(false negative) = 5, cost(false positive) = 1, giving a cost-minimizing threshold t = 1/6 ≈ 0.167 on the fitted P(spam).
- Why. A missed phishing/spam email (delivered) is assumed worse than a blocked legitimate email, matching the hypothesis in `PROPOSAL.md`. The ratio itself is illustrative, not sourced from a real provider's incident data.
- Alternative. The default 0.5 threshold (equivalent to assuming the two mistakes cost the same); rejected because the proposal's whole premise is that they don't.
- Revisit. If a real cost ratio is found (e.g. from a published phishing-incident cost study), replace 5:1 with that number — `analysis.ipynb`'s Decision section already shows how much the threshold and cost move as the ratio changes.

## 2026-12-01: dataset — switch primary data to SpamAssassin raw text (reviewer issue #1)

- Decision. Make the Apache SpamAssassin public corpus (raw email text, Apache License 2.0) the primary data for the decision model. Add a frozen `all-MiniLM-L6-v2` sentence-embedding logistic regression as the primary model, scored against the always-deliver baseline and against a word-count (`CountVectorizer`) logistic regression on the same messages. Keep the Spambase run from 2026-11-11 as the frequency-feature comparison case; it is not replaced.
- Why. `VadimSokolov` opened repo issue #1 ("Encode the raw message, then keep the logistic rule") on 2026-11-12, pointing out Spambase was reduced to 57 frequencies before release, so it has no text left to embed. Reviewer feedback directly changes the data, so it is recorded here per this file's own rule.
- Alternative. Keep Spambase only and argue the frequency features are "close enough" to an embedding; rejected because the reviewer explicitly ruled this out, and it is true: there is no raw message in that file to encode.
- Revisit. If the embedding underperforms the word-count model badly enough to not be worth presenting as "the" model (see the 2026-12-01 model-comparison entry below), reconsider which model the Decision section is actually built on.

## 2026-12-01: model comparison — word counts beat the frozen embedding

- Decision. Report the honest result: on the SpamAssassin test split, word-count logistic regression scores 0.038 cost units/email, the frozen `all-MiniLM-L6-v2` embedding logistic regression scores 0.094, and the always-deliver baseline scores 0.756 (seed 0, 80/20 stratified split, cost(FN)=5, cost(FP)=1). The embedding beats the baseline but does not beat word counts, contrary to the reviewer's stated expectation ("the embedding has to beat the word counts").
- Why. Checked whether MiniLM's 256-token truncation was the cause by re-running with chunk-and-mean-pool embeddings over the full message (no truncation): cost was 0.098, not better. 2002 spam relies on blatant, surface-level lexical and formatting markers (dollar signs, "FREE", repeated phrases) that a raw count vector preserves exactly and a general-purpose semantic embedding compresses away, since MiniLM was trained for sentence similarity, not spam detection. Reporting a worse number than predicted, with the ruled-out explanation, is more defensible than forcing a result.
- Alternative. Fine-tune the embedding model on this corpus to recover lexical sensitivity; rejected because the reviewer explicitly said to leave the embedding pretrained ("a few thousand emails is not a corpus to train word vectors on").
- Revisit. If a later, more lexically-sensitive sentence embedding model is swapped in, or if the corpus is combined with a larger/modern phishing set, re-run this comparison — the gap may close or reverse.
