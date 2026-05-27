---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: other tier 2 PRAN related problem
- text: PRAN application pending allotment for months
- text: PRAN card not received even after 30 days
- text: personal information wrongly captured in PRAN
- text: tier II PRAN details mismatch with records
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
- **Number of Classes:** 15 classes
<!-- - **Training Dataset:** [Unknown](https://huggingface.co/datasets/unknown) -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Repository:** [SetFit on GitHub](https://github.com/huggingface/setfit)
- **Paper:** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)
- **Blogpost:** [SetFit: Efficient Few-Shot Learning Without Prompts](https://huggingface.co/blog/setfit)

### Model Labels
| Label                                                           | Examples                                                                                                                                                                                               |
|:----------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PRAN card not received                                          | <ul><li>'PRAN card not received at my address'</li><li>'physical PRAN card not delivered after dispatch'</li><li>'PRAN card missing despite dispatch confirmation'</li></ul>                           |
| PRAN allotted but cards not received                            | <ul><li>'PRAN number allotted but physical card not received'</li><li>'PRAN generated but card never delivered'</li><li>'PRAN allotted long back but welcome kit not received'</li></ul>               |
| PRAN not allotted /partially allotted                           | <ul><li>'PRAN not allotted after registration submitted'</li><li>'PRAN application pending allotment for months'</li><li>'PRAN partially allotted registration incomplete'</li></ul>                   |
| Error in PRAN Details - Tier I                                  | <ul><li>'wrong name in tier 1 PRAN account'</li><li>'name mismatch between PAN and PRAN tier I'</li><li>'date of birth incorrect in tier 1 PRAN details'</li></ul>                                     |
| Error in PRAN Details - Tier II                                 | <ul><li>'incorrect details in tier 2 PRAN account'</li><li>'tier II PRAN information showing wrong data'</li><li>'wrong personal data in tier 2 PRAN details'</li></ul>                                |
| Incorrect PRAN account details (on registration) - Personal     | <ul><li>'wrong personal details entered during PRAN registration'</li><li>'name address DOB incorrect at time of registration'</li><li>'personal information wrongly captured in PRAN'</li></ul>       |
| Incorrect PRAN account details (on registration) - Employment   | <ul><li>'employment details incorrect during PRAN registration'</li><li>'wrong employer information entered at registration'</li><li>'designation and department wrong in registration form'</li></ul> |
| Incorrect PRAN account details (on registration) - Nomination   | <ul><li>'wrong nominee details entered during registration'</li><li>'nomination information incorrect in PRAN registration'</li><li>'nominee name and relationship wrongly captured'</li></ul>         |
| Incorrect PRAN account details (on registration) - Scheme Setup | <ul><li>'wrong scheme preference selected during registration'</li><li>'incorrect investment choice in PRAN setup'</li><li>'scheme allocation error at registration time'</li></ul>                    |
| PRAN Account not in active status - Tier I                      | <ul><li>'PRAN tier 1 account showing inactive status'</li><li>'tier I PRAN deactivated or dormant unexpectedly'</li><li>'PRAN tier 1 blocked cannot do any transactions'</li></ul>                     |
| PRAN Account not in active status - Tier II                     | <ul><li>'tier II PRAN account showing inactive status'</li><li>'tier 2 PRAN dormant or blocked by system'</li><li>'tier II account status not active'</li></ul>                                        |
| Request for duplicate PRAN card not initiated by PAO            | <ul><li>'duplicate PRAN card request pending at PAO'</li><li>'PAO not processing my duplicate PRAN card request'</li><li>'duplicate card request submitted but PAO has not initiated'</li></ul>        |
| Request for PRAN card reprint not initiated by POP-SP           | <ul><li>'PRAN card reprint request pending with POP-SP'</li><li>'POP service provider not processing PRAN card reprint'</li><li>'reprint request submitted but POP-SP has not initiated'</li></ul>     |
| Others - Tier I                                                 | <ul><li>'tier I PRAN issue requiring assistance'</li><li>'other tier 1 PRAN related problem'</li><li>'tier I PRAN miscellaneous issue needs attention'</li></ul>                                       |
| Others - Tier II                                                | <ul><li>'tier II PRAN issue requiring assistance'</li><li>'other tier 2 PRAN related problem'</li><li>'tier II PRAN miscellaneous issue needs attention'</li></ul>                                     |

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
preds = model("other tier 2 PRAN related problem")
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
| Word count   | 3   | 6.7882 | 9   |

| Label                                                           | Training Sample Count |
|:----------------------------------------------------------------|:----------------------|
| Error in PRAN Details - Tier I                                  | 7                     |
| Error in PRAN Details - Tier II                                 | 5                     |
| Incorrect PRAN account details (on registration) - Employment   | 5                     |
| Incorrect PRAN account details (on registration) - Nomination   | 5                     |
| Incorrect PRAN account details (on registration) - Personal     | 5                     |
| Incorrect PRAN account details (on registration) - Scheme Setup | 5                     |
| Others - Tier I                                                 | 5                     |
| Others - Tier II                                                | 5                     |
| PRAN Account not in active status - Tier I                      | 7                     |
| PRAN Account not in active status - Tier II                     | 5                     |
| PRAN allotted but cards not received                            | 6                     |
| PRAN card not received                                          | 7                     |
| PRAN not allotted /partially allotted                           | 8                     |
| Request for PRAN card reprint not initiated by POP-SP           | 5                     |
| Request for duplicate PRAN card not initiated by PAO            | 5                     |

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
| 0.0047 | 1    | 0.1822        | -               |
| 0.0469 | 10   | 0.1345        | -               |
| 0.0939 | 20   | 0.127         | -               |
| 0.1408 | 30   | 0.0987        | -               |
| 0.1878 | 40   | 0.0851        | -               |
| 0.2347 | 50   | 0.0572        | -               |
| 0.2817 | 60   | 0.073         | -               |
| 0.3286 | 70   | 0.0519        | -               |
| 0.3756 | 80   | 0.0541        | -               |
| 0.4225 | 90   | 0.0401        | -               |
| 0.4695 | 100  | 0.0563        | -               |
| 0.5164 | 110  | 0.0331        | -               |
| 0.5634 | 120  | 0.0266        | -               |
| 0.6103 | 130  | 0.0308        | -               |
| 0.6573 | 140  | 0.0284        | -               |
| 0.7042 | 150  | 0.024         | -               |
| 0.7512 | 160  | 0.0204        | -               |
| 0.7981 | 170  | 0.0174        | -               |
| 0.8451 | 180  | 0.0275        | -               |
| 0.8920 | 190  | 0.0261        | -               |
| 0.9390 | 200  | 0.0263        | -               |
| 0.9859 | 210  | 0.0182        | -               |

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