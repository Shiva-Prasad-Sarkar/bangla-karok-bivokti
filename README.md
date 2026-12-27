# Beyond Surface Markers: Bengali Karok–Bivokti Disambiguation

Code and results for **Beyond Surface Markers: A Context-Aware Hybrid Framework for Bengali Karok–Bivokti Disambiguation**, by Aditi Roy Adri, Shiva Prasad Sarkar, Emtiaz Halim Mazumder (BRAC University, Dhaka, Bangladesh). 2nd International Student Research Conference (ISRC 2026), oral presentation, 28 December 2026.

- **Dataset:** Bangla Karok–Bivokti Dataset on Mendeley Data, https://doi.org/10.17632/35yngd24hj.1
- **Code:** this repository, https://github.com/Shiva-Prasad-Sarkar/bangla-karok-bivokti

## The question

In Bengali, the ending of a noun (bivokti) does not decide its role (karok):

| Sentence | Meaning | তিলে is |
|---|---|---|
| তিলে তেল আছে | There is oil in sesame | অধিকরণ, a place |
| তিলে তেল হয় | Oil comes from sesame | অপাদান, a source |

Only the verb changed. In our dataset of 2,144 targets, the most frequent karok of each ending is right for only 40% of them (cross-validated). Can a computer find the karok when the ending does not show it?

## Systems

- **Grammar rules**: hand-written rules from the ending, postpositions and cue words.
- **Logistic regression and linear SVM**: classical models on letters, words and grammar evidence.
- **BanglaBERT** ([csebuetnlp/banglabert](https://huggingface.co/csebuetnlp/banglabert)), fine-tuned on the sentence with the target marked.
- **Hybrid**: BanglaBERT reads the sentence together with grammar evidence written as text: the ending, the position, cue words, word classes (BNLP tagger) and the answer of the rules.
- **Question model**: BanglaBERT answers the grammar teacher's yes/no questions (who? to whom? with what? from where? ...); the first "yes" in a fixed order gives the karok, so every answer has a reason.

## Main results

Five-fold cross-validation, near-identical sentences kept in the same fold. Neural models: mean ± sd of three seeds.

| System | Macro-F1 | Accuracy | Right on difficult targets |
|---|---|---|---|
| Most frequent karok of the ending | 0.343 | 0.402 | 7% |
| Grammar rules | 0.460 | 0.477 | 20% |
| Logistic regression | 0.679 | 0.674 | 58% |
| Linear SVM | 0.680 | 0.675 | 59% |
| BanglaBERT | 0.796 ± 0.014 | 0.801 | 76% |
| Hybrid: BanglaBERT + grammar evidence | 0.807 ± 0.008 | 0.813 | 77% |
| Question model: answers the grammar questions | 0.782 ± 0.006 | 0.791 | 75% |

95% intervals from a paired bootstrap over sentence clusters (2,000 samples); reliable means that the interval does not include zero.

| Comparison | Macro-F1 difference | 95% interval | Reliable |
|---|---|---|---|
| Question model vs BanglaBERT | -0.022 | -0.039 to -0.004 | yes |
| Question model vs Hybrid | -0.027 | -0.045 to -0.009 | yes |
| Hybrid vs BanglaBERT | +0.005 | -0.010 to +0.019 | no |
| Hybrid vs Linear SVM | +0.146 | +0.122 to +0.169 | yes |
| BanglaBERT vs Linear SVM | +0.141 | +0.117 to +0.166 | yes |
| Linear SVM vs Grammar rules | +0.220 | +0.190 to +0.251 | yes |

Further findings:

- **Little data.** With 25% of the training data, the hybrid is reliably better than BanglaBERT alone: 0.65 against 0.60, difference +0.047 [+0.027, +0.067]. These models were trained before the final label review and scored on the final labels.
- **Moved words.** After the target is moved in 212 sentences, BanglaBERT changes its answer in 9.6% of them and the hybrid in 6.8%. The difference is not reliable (interval -7.1 to 0.0 points).
- **Removing one kind of evidence** does not lower the hybrid's score reliably; no single clue is essential.
- **Translation.** NLLB-200 changes the role of many targets (for example, বুলবুলিতে ধান খেয়েছে becomes "He ate rice in the bubble"). Rewriting the ending with the correct karok lowers the share of changed roles in 292 sentences from 24.7% to 7.2% by automatic score. A check by one person found that the role was still lost in 9 of 30 rewritten sentences.

## Repository

| Path | Content |
|---|---|
| `karok_bivokti_preprocessing_eda.ipynb` | Cleans the collected data and writes the final dataset |
| `karok_feasibility_analysis.ipynb` | First checks of the data: ambiguity, leaks, near-copies |
| `karok_annotation_pilot.ipynb` | Makes the annotation sheets and measures the agreement (pilot and round 2) |
| `karok_label_review.ipynb` | Lists doubtful labels for review |
| `karok_experiments.ipynb` | Grammar evidence, folds, rules and classical models; scores all models |
| `karok_transformer.ipynb` | BanglaBERT, the hybrid and the ablations (GPU) |
| `karok_question_attention.ipynb` | The question model (GPU) |
| `karok_analysis_extra.ipynb` | Less training data, moved words, errors, synthetic data |
| `karok_synthetic.ipynb` | Writes the synthetic training sentences |
| `karok_translation.ipynb` | The translation study with NLLB and a small chat model (GPU) |
| `karok_review_effect.ipynb` | Scores earlier predictions on the corrected labels |
| `karok_release.ipynb` | Builds the Mendeley and GitHub release (this package) |
| `results/` | The result tables of the final run (see `results/README.md`) |
| `requirements.txt` | Python packages and the versions we used |

The notebooks are saved without outputs.

## How to run

1. **Python 3.14** and the packages in `requirements.txt`. The neural models ran on one laptop GPU with 4 GB of memory (NVIDIA RTX 3050 Ti).
2. **Data.** Download the dataset from Mendeley Data (https://doi.org/10.17632/35yngd24hj.1) and put the Excel file at `Final Dataset/Bangla_Karok_Bivokti_Dataset_Final.xlsx`. The code reads the sheet `Karok_Bivokti_Data`.
3. **Folder.** Each notebook sets `PROJECT_DIR` in its first code cell to our folder (`D:\Documents\Karok-Bivokti`). Change it to the folder of this repository.
4. **Models.** BanglaBERT, NLLB-200 (`facebook/nllb-200-distilled-1.3B` and `-600M`) and Qwen3-1.7B are downloaded from Hugging Face. The word-class tagger is the CRF model of BNLP: `karok_experiments.ipynb` downloads `bn_pos.pkl` from the BNLP repository and takes out the CRF model bytes with `pickletools`, without unpickling.
5. **Run**, from the repository folder (PowerShell):

```powershell
$opt = "--ExecutePreprocessor.kernel_name=python3", "--ExecutePreprocessor.timeout=-1"
$out = "Experiments\corrected"

# 1. grammar evidence, folds, rules and classical models
$env:KAROK_DATA = "corrected"
python -m jupyter nbconvert --to notebook --execute karok_experiments.ipynb --output-dir $out --output karok_experiments_corrected.ipynb $opt
Remove-Item Env:KAROK_DATA

# 2. BanglaBERT and the hybrid (GPU, about two hours), then the question model
$env:KAROK_DATA_DIR = $out; $env:KAROK_OUT_DIR = $out; $env:KAROK_PROBE = "1"
$env:KAROK_MAIN_MODELS = "transformer_only,hybrid_text"; $env:KAROK_SKIP_ABLATIONS = "1"
python -m jupyter nbconvert --to notebook --execute karok_transformer.ipynb --output-dir $out --output karok_transformer_corrected.ipynb $opt
$env:KAROK_MODELS = "qga_table"
python -m jupyter nbconvert --to notebook --execute karok_question_attention.ipynb --output-dir $out --output karok_question_attention_corrected.ipynb $opt
Remove-Item Env:KAROK_DATA_DIR, Env:KAROK_OUT_DIR, Env:KAROK_PROBE, Env:KAROK_MAIN_MODELS, Env:KAROK_SKIP_ABLATIONS, Env:KAROK_MODELS

# 3. score all models, then the extra analysis
$env:KAROK_DATA = "corrected"
python -m jupyter nbconvert --to notebook --execute karok_experiments.ipynb --output-dir $out --output karok_experiments_corrected.ipynb $opt
python -m jupyter nbconvert --to notebook --execute karok_analysis_extra.ipynb --output-dir $out --output karok_analysis_extra_corrected.ipynb $opt
Remove-Item Env:KAROK_DATA
```

Some notebooks also read working files that are not public: the collected raw files with their sources (preprocessing), the answer keys and review sheets of the annotation (annotation, label review, question model) and hand-check sheets (word order, synthetic data, translation). Those steps can be read here but not repeated exactly. The annotators' answers are public on Mendeley Data as CSV. Please ask us if you need more.

## Use of AI tools

Much of the code in this repository was written with the help of an AI coding assistant (Claude Code). The research question, the collected data, the annotation and the decisions about the research are the authors'.

## Citation

Dataset:

> Sarkar, Shiva Prasad; Adri, Aditi Roy; Mazumder, Emtiaz Halim (2026), “Bangla Karok–Bivokti Dataset: Bengali Sentences Labelled with Karok (Case Role) and Bivokti (Case Ending)”, Mendeley Data, V1, doi: 10.17632/35yngd24hj.1

```bibtex
@misc{karok_bivokti_dataset_2026,
  author    = {Sarkar, Shiva Prasad and Adri, Aditi Roy and Mazumder, Emtiaz Halim},
  title     = {Bangla Karok--Bivokti Dataset: Bengali Sentences Labelled with Karok (Case Role) and Bivokti (Case Ending)},
  year      = {2026},
  publisher = {Mendeley Data},
  version   = {1},
  doi       = {10.17632/35yngd24hj.1}
}
```

## Licence

Code: MIT (see `LICENSE`). Dataset: CC BY-NC 4.0, see the dataset page on Mendeley Data.
