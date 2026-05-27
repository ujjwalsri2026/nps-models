---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: tier 1 withdrawal processed but money not in bank
- text: tier 2 voluntary withdrawal request stuck
- text: partial withdrawal for housing or education not processed
- text: partial withdrawal request not initiated
- text: withdrawal request accepted but no action taken
metrics:
- accuracy
pipeline_tag: text-classification
library_name: setfit
inference: true
base_model: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
---

# SetFit with sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2

This is a [SetFit](https://github.com/huggingface/setfit) model that can be used for Text Classification. This SetFit model uses [sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) as the Sentence Transformer embedding model. A [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) instance is used for classification.

The model has been trained using an efficient few-shot learning technique that involves:

1. Fine-tuning a [Sentence Transformer](https://www.sbert.net) with contrastive learning.
2. Training a classification head with features from the fine-tuned Sentence Transformer.

## Model Details

### Model Description
- **Model Type:** SetFit
- **Sentence Transformer body:** [sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2)
- **Classification head:** a [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) instance
- **Maximum Sequence Length:** 128 tokens
- **Number of Classes:** 10 classes
<!-- - **Training Dataset:** [Unknown](https://huggingface.co/datasets/unknown) -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Repository:** [SetFit on GitHub](https://github.com/huggingface/setfit)
- **Paper:** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)
- **Blogpost:** [SetFit: Efficient Few-Shot Learning Without Prompts](https://huggingface.co/blog/setfit)

### Model Labels
| Label                                                                      | Examples                                                                                                                                                                                          |
|:---------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tier II withdrawal not initiated                                           | <ul><li>'tier 2 withdrawal request not initiated in system'</li><li>'tier II withdrawal option not available on portal'</li><li>'unable to initiate withdrawal from tier 2 account'</li></ul>     |
| Tier II Withdrawal amount not received                                     | <ul><li>'tier 2 withdrawal amount not credited to bank'</li><li>'tier II withdrawal approved but money not received'</li><li>'tier 2 withdrawal processed but amount pending in bank'</li></ul>   |
| Tier 1 withdrawal amount not received                                      | <ul><li>'tier 1 withdrawal amount not credited to bank account'</li><li>'tier I exit amount not received after approval'</li><li>'tier 1 withdrawal processed but money not in bank'</li></ul>    |
| Withdrawal amount not received                                             | <ul><li>'withdrawal amount not credited to bank account'</li><li>'withdrawal approved but money not received in bank'</li><li>'withdrawal processed but amount still pending'</li></ul>           |
| Withdrawal Instructions not effected                                       | <ul><li>'withdrawal instructions submitted but not executed'</li><li>'withdrawal instruction given but not processed by system'</li><li>'switch or withdrawal instruction not effected'</li></ul> |
| Partial withdrawal not initiated / not authorised / amount not received    | <ul><li>'partial withdrawal request not initiated'</li><li>'partial withdrawal not authorised by nodal office'</li><li>'partial withdrawal amount not received in bank'</li></ul>                 |
| Exit not initiated / not authorised / amount not received                  | <ul><li>'exit request not initiated for full withdrawal'</li><li>'full exit withdrawal not authorised by nodal office'</li><li>'exit withdrawal amount not received in bank'</li></ul>            |
| Pre-mature withdrawal not initiated / not authorised / amount not received | <ul><li>'premature withdrawal request not initiated in system'</li><li>'early withdrawal before retirement not authorised'</li><li>'pre-mature exit amount not received in bank'</li></ul>        |
| Death withdrawal not initiated / not authorised / amount not received      | <ul><li>'death withdrawal claim not initiated by office'</li><li>'death claim withdrawal amount not received by nominee'</li><li>'legal heir death withdrawal pending settlement'</li></ul>       |
| Others                                                                     | <ul><li>'withdrawal related issue requiring assistance'</li><li>'general withdrawal problem not fitting specific category'</li><li>'withdrawal issue needs manual review'</li></ul>               |

## Uses

### Direct Use for Inference

First install the SetFit library:

```bash
pip install setfit
```

Then you can load this model and run inference.

```python
from setfit import SetFitModel

# Download from the 🤗 Hub
model = SetFitModel.from_pretrained("setfit_model_id")
# Run inference
preds = model("partial withdrawal request not initiated")
```

<!--
### Downstream Use

*List how someone could finetune this model on their own dataset.*
-->

<!--
### Out-of-Scope Use

*List how the model may foreseeably be misused and address what users ought not to do with the model.*
-->

<!--
## Bias, Risks and Limitations

*What are the known or foreseeable issues stemming from this model? You could also flag here known failure cases or weaknesses of the model.*
-->

<!--
### Recommendations

*What are recommendations with respect to the foreseeable issues? For example, filtering explicit content.*
-->

## Training Details

### Training Set Metrics
| Training set | Min | Median | Max |
|:-------------|:----|:-------|:----|
| Word count   | 3   | 6.5231 | 9   |

| Label                                                                      | Training Sample Count |
|:---------------------------------------------------------------------------|:----------------------|
| Death withdrawal not initiated / not authorised / amount not received      | 7                     |
| Exit not initiated / not authorised / amount not received                  | 7                     |
| Others                                                                     | 6                     |
| Partial withdrawal not initiated / not authorised / amount not received    | 8                     |
| Pre-mature withdrawal not initiated / not authorised / amount not received | 6                     |
| Tier 1 withdrawal amount not received                                      | 6                     |
| Tier II Withdrawal amount not received                                     | 6                     |
| Tier II withdrawal not initiated                                           | 6                     |
| Withdrawal Instructions not effected                                       | 6                     |
| Withdrawal amount not received                                             | 7                     |

### Training Hyperparameters
- batch_size: (16, 16)
- num_epochs: (1, 1)
- max_steps: -1
- sampling_strategy: oversampling
- num_iterations: 20
- body_learning_rate: (2e-05, 2e-05)
- head_learning_rate: 0.01
- loss: CosineSimilarityLoss
- distance_metric: cosine_distance
- margin: 0.25
- end_to_end: False
- use_amp: False
- warmup_proportion: 0.1
- l2_weight: 0.01
- seed: 42
- eval_max_steps: -1
- load_best_model_at_end: False

### Training Results
| Epoch  | Step | Training Loss | Validation Loss |
|:------:|:----:|:-------------:|:---------------:|
| 0.0061 | 1    | 0.1475        | -               |
| 0.0613 | 10   | 0.1834        | -               |
| 0.1227 | 20   | 0.1587        | -               |
| 0.1840 | 30   | 0.1032        | -               |
| 0.2454 | 40   | 0.0702        | -               |
| 0.3067 | 50   | 0.0477        | -               |
| 0.3681 | 60   | 0.0463        | -               |
| 0.4294 | 70   | 0.0381        | -               |
| 0.4908 | 80   | 0.0329        | -               |
| 0.5521 | 90   | 0.0319        | -               |
| 0.6135 | 100  | 0.0228        | -               |
| 0.6748 | 110  | 0.0196        | -               |
| 0.7362 | 120  | 0.0187        | -               |
| 0.7975 | 130  | 0.014         | -               |
| 0.8589 | 140  | 0.0155        | -               |
| 0.9202 | 150  | 0.0143        | -               |
| 0.9816 | 160  | 0.0203        | -               |

### Framework Versions
- Python: 3.9.6
- SetFit: 1.1.3
- Sentence Transformers: 3.0.1
- Transformers: 4.41.2
- PyTorch: 2.8.0
- Datasets: 2.19.1
- Tokenizers: 0.19.1

## Citation

### BibTeX
```bibtex
@article{https://doi.org/10.48550/arxiv.2209.11055,
    doi = {10.48550/ARXIV.2209.11055},
    url = {https://arxiv.org/abs/2209.11055},
    author = {Tunstall, Lewis and Reimers, Nils and Jo, Unso Eun Seo and Bates, Luke and Korat, Daniel and Wasserblat, Moshe and Pereg, Oren},
    keywords = {Computation and Language (cs.CL), FOS: Computer and information sciences, FOS: Computer and information sciences},
    title = {Efficient Few-Shot Learning Without Prompts},
    publisher = {arXiv},
    year = {2022},
    copyright = {Creative Commons Attribution 4.0 International}
}
```

<!--
## Glossary

*Clearly define terms in order to be accessible across audiences.*
-->

<!--
## Model Card Authors

*Lists the people who create the model card, providing recognition and accountability for the detailed work that goes into its construction.*
-->

<!--
## Model Card Contact

*Provides a way for people who have updates to the Model Card, suggestions, or questions, to contact the Model Card authors.*
-->