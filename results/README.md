# Results

The result tables of the final run, as written by the notebooks. `id` and `row_id` are the `id` column of the dataset.

| Folder | Content |
|---|---|
| `main/` | Main table (`paper_table_main.csv`), comparisons with bootstrap intervals, F1 per karok, how much the hybrid relies on each kind of evidence, examples, the experiment items with their grammar evidence and folds, training logs |
| `main/predictions/` | The prediction of every system for every target: `row_id`, `fold`, `pred`. Neural models: one file per seed |
| `question_model/` | Agreement of the question model with the annotators, and its explanation for each target |
| `word_order/` | The 212 sentences with a moved target and how often each model changed its answer |
| `errors/` | Errors by karok and the most frequent confusions |
| `label_review_effect/` | Earlier predictions scored on the corrected labels: learning curve (25% and 50% of the data), removed evidence (ablation), synthetic data, translation |
| `translation/` | How often NLLB changes the role in translation, per karok, before and after rewriting the ending |
