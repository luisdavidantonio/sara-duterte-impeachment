# VP Sara Duterte Impeachment Trial (Day 51): NLP, ML, DimRed & Fuzzy Lab

Interactive research dashboard and metadata dataset analyzing all 20 Senator-Judges' Article II roll-call speeches delivered on December 17, 2026 (`n = 20`, `25,292` spoken words, `1,602` sentences, `217` indexed chunks). The full verbatim transcript markdown and speech `text` column are kept private locally.

**Live Dashboard:** [https://luisdavidantonio.github.io/sara-duterte-impeachment/](https://luisdavidantonio.github.io/sara-duterte-impeachment/)

## Included Files
* [`index.html`](index.html): Standalone 7-tab interactive dashboard featuring:
  1. **Explorer & Timeline**: Proportional broadcast timeline, speaking pace metrics, 14-vote arc, and sortable 20-row dataset table with CSV download.
  2. **Arguments & Themes**: 10-pillar argument mining stance matrix (`+G` / `+A` / `X`), 14-theme citation heatmap, 6-gram overlap audit, and cross-senator floor network.
  3. **Code-Switching & Whisper**: EN/TL/BIS mix, Legal (`64.9% EN`) vs. Civic Appeals (`36.9% EN`) test, speech trajectory & WPM regressions, and verified Whisper Taglish WER audit (`10.29%`).
  4. **Classification & Vote Lab**: 5-fold Sentence Language ID (`Naive Bayes`, `LogReg`, `SVM`), Paragraph->Vote LOSO vs. Naive Random speaker-leakage audit, CART tree, and First-50% Scrubbed Vote Prediction.
  5. **PCA, LSA & ICA**: Switchable 2D projections (`PCA`, `TruncatedSVD`, `Text FastICA`), PC1 word loadings, and synthetic Cocktail-Party Audio FastICA unmixing (`|r| = 1.000`).
  6. **Fuzzy Computing**: Fuzzy language memberships, Fuzzy C-Means (`C=2` / `C=3`), and live 27-rule Mamdani FIS simulator.
  7. **Q&A Search & Style**: Client-side BM25 + TF-IDF search with direct YouTube jump links, Notable Speeches Radar, Stylometrics, and Linguistic Complexity.
* [`speeches_dataset.csv`](speeches_dataset.csv): Structured metadata CSV (`20` rows: order, speaker, vote, timestamps, duration, YouTube URL, word count, WPM, sentence count, EN/TL/BIS percentages, mixed-sentence share; full speech `text` excluded).
