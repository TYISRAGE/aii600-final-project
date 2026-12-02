# Data

Two datasets. SpamAssassin (raw text) is the primary data for the decision model (see `decisions.md`, 2026-12-01 entry, reviewer issue #1). Spambase (pre-extracted frequencies) is kept as the frequency-feature comparison case.

## SpamAssassin public corpus (primary)

Source: Apache SpamAssassin public corpus (https://spamassassin.apache.org/old/publiccorpus/), the 2002-10-10 release. Released under the Apache License 2.0, which permits republishing, so the archives are attached to this fork's `data` GitHub release rather than committed to git.

- Files: `easy_ham.tar.bz2`, `hard_ham.tar.bz2`, `spam.tar.bz2` (each extracts to a folder of raw RFC 822 email messages; `easy_ham`/`hard_ham` are not spam, `spam` is spam)
- SHA-256:
  - `easy_ham.tar.bz2`: `f9fc56e1f68780f9afdc6d23a2e24c4584af988afc58bbfabae500e51f3a2f36`
  - `hard_ham.tar.bz2`: `7cd46378877e00caa4e943920a854e2ef95ac29e296cf2a3ce691fb4104c4fbd`
  - `spam.tar.bz2`: `048c2d2e61ff13f7cef88788c7184ee57dbc9049c58e5bd706fdb8537e9bac81`
- Unit of observation: one email, as raw text (subject + body, headers stripped in processing)
- Sample size: 3,301 usable messages (2,551 easy ham + 250 hard ham + 500 spam). One file in `spam/` (`0000.*`) is a leftover file-rename script bundled in the archive by mistake, not a message, and is dropped during parsing.
- Time span: collected and released 2002 (various contributor mailboxes and a spam-trap feed; exact per-message dates are in each message's own `Date` header, not in the archive metadata)

Download and extract:

```bash
gh release download data --dir data/raw_spamassassin --pattern "*.tar.bz2" --repo TYISRAGE/aii600-final-project
cd data/raw_spamassassin && tar xjf easy_ham.tar.bz2 && tar xjf hard_ham.tar.bz2 && tar xjf spam.tar.bz2
```

Or directly from the source:

```bash
curl -sL https://spamassassin.apache.org/old/publiccorpus/20021010_easy_ham.tar.bz2 -o data/raw_spamassassin/easy_ham.tar.bz2
curl -sL https://spamassassin.apache.org/old/publiccorpus/20021010_hard_ham.tar.bz2 -o data/raw_spamassassin/hard_ham.tar.bz2
curl -sL https://spamassassin.apache.org/old/publiccorpus/20021010_spam.tar.bz2 -o data/raw_spamassassin/spam.tar.bz2
```

`analysis.ipynb`'s Data section parses these folders directly; there is no separate processed CSV to check a hash against.

## Spambase (frequency-feature comparison case)

Source: UCI Machine Learning Repository, "Spambase" dataset (https://archive.ics.uci.edu/dataset/94/spambase), DOI 10.24432/C53G6X. Released under CC BY 4.0, which permits republishing, so the file is attached to this fork's `data` GitHub release rather than committed to git.

- File: `data/spambase.csv` (renamed from the source's `spambase.data`; comma-separated, no header row — column order follows `spambase.names`)
- SHA-256: `b1ef93de71f97714d3d7d4f58fc9f718da7bbc8ac8a150eff2778616a8097b12`
- Unit of observation: one email (57 numeric features + binary spam label)
- Sample size: 4,601
- Time span: collected circa 1999 at Hewlett-Packard Labs (exact dates not published by the source)

Download from the source directly:

```bash
curl -sL https://archive.ics.uci.edu/static/public/94/spambase.zip -o data/raw/spambase.zip
unzip -o data/raw/spambase.zip -d data/raw
cp data/raw/spambase.data data/spambase.csv
```

Or, once the release exists:

```bash
gh release download data --dir data --pattern "spambase.csv" --repo TYISRAGE/aii600-final-project
```
