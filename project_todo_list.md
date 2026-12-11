# CSE752 Bangla OCR — Todo list

Work top to bottom. Section numbers (§) point to the brief.

## Phase 0 — Setup
- [ ] Create one Git repo with folders: `src/`, `data/`, `results/`, `report/`
- [ ] Add empty `README.md`, `CONTRIBUTIONS.md`, `data/README.md`
- [ ] Split ownership among the 5 members (every member must commit code and writing)
- [ ] Pick a language/stack (e.g. Python + numpy + matplotlib) and a LaTeX template for the paper

## Phase 1 — Data (§5)
- [ ] Get the course's distributed pair table (`doc_id, line_id, split, gt, ocr, source`)
- [ ] Check every required column exists; keep the given `split` column unchanged
- [ ] Check for pages that identify a person → if any, keep file local and only record filename + checksum
- [ ] Record SHA-256 checksum of the file
- [ ] Drop broken rows (empty gt, bad encoding, etc.) and log each one with its reason
- [ ] Count documents and lines by split and by source
- [ ] (Optional) Add outside lines as `source=group`, train only, each checked by a second member
- [ ] Write `data/README.md`: schema, checksum, what was kept local, dropped rows

## Phase 2 — Normalization (Algorithm 1)
- [ ] Unicode NFC
- [ ] Remove U+200D and U+200C; count how many were in test
- [ ] Keep Bangla digits ০–৯ separate from ASCII digits (or declare otherwise before any fit)
- [ ] Collapse whitespace runs to one space, trim ends
- [ ] Leave hasanta, matras, ং ঃ ঁ in place
- [ ] Unit test the function

## Phase 3 — Segmentation (§6.1)
- [ ] Code-point split (list of characters after normalization)
- [ ] Grapheme-cluster split by the brief's rule: hasanta + next code point stay with the base; matras and ং ঃ ঁ stay on their cluster
- [ ] Unit test: কা = 1 cluster, ক = 1 cluster; a conjunct like ক্ষ = 1 cluster

## Phase 4 — Edit distance (Algorithm 2)
- [ ] Write the Levenshtein DP yourselves (works on any list: code points, clusters, words)
- [ ] Add a backtrace that labels each edit: insertion / deletion / substitution
- [ ] Sanity tests (§7.1):
  - [ ] কলম vs কলন → distance 1, CER 1/3, counts in CERkey (ন is a key char)
  - [ ] কা vs ক → distance 1, CER 1/2; grapheme CER = 1; NOT in CERkey
- [ ] Empty hypothesis → distance = |reference|

## Phase 5 — Error rates and edit types (§6.2, RQ1)
- [ ] CER (code points), CERg (clusters), WER (words) — summed distance / summed reference length
- [ ] CERkey: edits touching the fixed key set (শ ষ স ণ ন য য় ড ড় ব র ০–৯); write down the exact definition and denominator you use
- [ ] Edit-type classifier: matra, conjunct (hasanta involved), look-alike letter (key set), dropped space
- [ ] Run all of it on val only while designing

## Phase 6 — Score S (§6.3, RQ2)
- [ ] Implement S = 1 − (wc·CERg + ww·WER + wk·CERkey), weights positive, sum to 1 (2 free params)
- [ ] Write down the rule for picking weights on train (e.g. grid search for a stated target)
- [ ] Fit on train, check on val
- [ ] (Optional) Try a replacement formula; keep it only if val comparison justifies it, within budget

## Phase 7 — Confidence c (§6.4, Algorithm 3, RQ3)
- [ ] Label y = 1 if grapheme distance = 0, else 0 (used for fitting only)
- [ ] Build word list from train gt only (a set)
- [ ] Compute median train OCR length
- [ ] Implement the 6 OCR-only features (none may read gt):
  - [ ] f1 fraction of non-space chars outside U+0980–U+09FF
  - [ ] f2 fraction of bad hasantas (end of string / before space, digit, or hasanta)
  - [ ] f3 fraction of tokens (≥2 chars) found in the word list
  - [ ] f4 length / median train OCR length, clipped to [0, 3]
  - [ ] f5 longest single-char run / length
  - [ ] f6 fraction of tokens mixing Bangla digit + letter
- [ ] Choose ≤6 features; write why any were dropped
- [ ] Fit logistic c = σ(b + Σθ·f) by minimizing mean Brier score on train
- [ ] Apply frozen (b, θ) to val; check Brier and ECE on val

## Phase 8 — Ablation and freeze
- [ ] Run one validation ablation (change a weight or remove a feature), record result
- [ ] Build the parameter table: every frozen number, its formula, the split it was fit on — total ≤12 (e.g. 2 weights + 7 logistic = 9; decide if the median length counts and say so)
- [ ] Save frozen params to a file, commit and tag it ("freeze") BEFORE touching test

## Phase 9 — Test run (once only)
- [ ] Run everything on test with frozen params
- [ ] CER, CERg, gap, WER, CERkey, edit mix (RQ1)
- [ ] S on test + val S at freeze (RQ2)
- [ ] Mean c, Brier, ECE with 10 near-equal-size bins (RQ3)
- [ ] Calibration plot (mean c vs fraction correct per bin) → `results/calibration.pdf`
- [ ] Document-level bootstrap, 1000 resamples: 2.5/97.5 percentiles of CERg, WER, S (and the CER gap)
- [ ] Write all numbers to `results/metrics.json`
- [ ] Make one command that reprints the test table from a clean checkout

## Phase 10 — Error reading (§8)
- [ ] Pick 10 failing test lines (y = 0), at least 5 involving key set or a matra
- [ ] Classify each: letter-shape confusion / broken conjunct / dropped space
- [ ] Full edit backtrace of one test line for the appendix (mark key-set hits)

## Phase 11 — Related work (§3)
- [ ] Read the 8 required refs [1]–[8]
- [ ] Find ≥4 more works, ≥2 on Bangla or Indic script
- [ ] Write ~1 page ending with the gap paragraph

## Phase 12 — Paper (§9), 8–12 pages
- [ ] Abstract (150–200 words)
- [ ] Introduction (problem + RQ1–RQ3 in own words)
- [ ] Related work
- [ ] Data (counts by split/source, added lines, dropped rows)
- [ ] Method (segmentation, score, confidence, parameter table; baseline vs own parts)
- [ ] Experiments (sanity checks, test table, calibration plot, ablation, intervals; say which RQ each table answers)
- [ ] Discussion & limitations (10 lines; can't claim: short-line confidence, test-built word list, personal pages)
- [ ] References (numeric, all cited, all listed)
- [ ] Appendix: backtrace, contribution table, form link
- [ ] Cross-check every number against `results/metrics.json`
- [ ] Commit as `report/report.pdf`

## Phase 13 — Repo finish and submit
- [ ] README: install steps, the reprint command, the parameter count
- [ ] CONTRIBUTIONS.md: one row per member (id + files written)
- [ ] Confirm all 5 members have commits
- [ ] Submit the form once: submitter id, all 5 ids, repo URL, direct link to report.pdf
