---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: contribution completely missing in tier I statement
- text: incorrect contribution shown in tier 1 account
- text: trustee bank has not uploaded contribution file
- text: late credit of contribution in tier 2 account
- text: delay in crediting tier II contribution to account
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
| Label                                                  | Examples                                                                                                                                                                                               |
|:-------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Incorrect contribution reflected - Tier I              | <ul><li>'wrong contribution amount credited in tier 1 account'</li><li>'tier I contribution amount mismatch in statement'</li><li>'paid one amount but different amount reflected in tier I'</li></ul> |
| Incorrect contribution reflected - Tier II             | <ul><li>'wrong contribution amount credited in tier 2 account'</li><li>'tier II contribution amount mismatch in statement'</li><li>'incorrect amount reflected in tier 2 statement'</li></ul>          |
| Contribution not reflected in account - Tier I         | <ul><li>'tier I contribution not reflected in NPS account'</li><li>'salary deducted but contribution not credited in tier I'</li><li>'payment made but tier 1 account not updated'</li></ul>           |
| Contribution not reflected in account - Tier II        | <ul><li>'tier II contribution not reflected in account'</li><li>'voluntary contribution not credited to tier 2'</li><li>'tier 2 payment made but not showing in account'</li></ul>                     |
| Delay in credit of contribution - Tier I               | <ul><li>'delay in crediting tier I contribution to account'</li><li>'tier I contribution credited after very long delay'</li><li>'contribution pending for many days in tier I'</li></ul>              |
| Delay in credit of contribution - Tier II              | <ul><li>'delay in crediting tier II contribution to account'</li><li>'tier 2 contribution credited late to account'</li><li>'tier II payment pending for long time'</li></ul>                          |
| Delay in uploading contribution amount by Trustee Bank | <ul><li>'trustee bank delayed in uploading contribution'</li><li>'contribution upload delayed by trustee bank'</li><li>'trustee bank has not uploaded contribution file'</li></ul>                     |
| Contribution details not uploaded                      | <ul><li>'employer contribution file not uploaded to system'</li><li>'contribution details missing because file not uploaded'</li><li>'employer has not uploaded contribution data'</li></ul>           |
| Incorrect contribution amount uploaded                 | <ul><li>'wrong contribution amount uploaded by employer'</li><li>'contribution file uploaded with incorrect amounts'</li><li>'employer uploaded wrong amount in contribution file'</li></ul>           |
| Incorrect contribution amount reflected                | <ul><li>'contribution amount reflected incorrectly in account'</li><li>'wrong amount showing after contribution processing'</li><li>'contribution credit amount does not match payment'</li></ul>      |
| Transaction ID not generated for the contribution file | <ul><li>'transaction ID not generated for contribution upload'</li><li>'no reference number created for contribution file'</li><li>'contribution file submitted but no transaction ID'</li></ul>       |
| Tier II Contribution not reflected in account          | <ul><li>'tier II voluntary contribution not reflected'</li><li>'tier 2 contribution payment not showing in account'</li><li>'tier II contribution deposited but not visible'</li></ul>                 |
| Incorrect Tier II contribution amount reflected        | <ul><li>'tier II contribution amount reflected incorrectly'</li><li>'wrong tier 2 contribution amount in account'</li><li>'tier II contribution credit amount is wrong'</li></ul>                      |
| Others - Tier I                                        | <ul><li>'tier I contribution issue requiring assistance'</li><li>'other tier 1 contribution related problem'</li><li>'general tier I contribution grievance'</li></ul>                                 |
| Others - Tier II                                       | <ul><li>'tier II contribution issue requiring assistance'</li><li>'other tier 2 contribution related problem'</li><li>'general tier II contribution grievance'</li></ul>                               |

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
preds = model("late credit of contribution in tier 2 account")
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
| Word count   | 3   | 6.7179 | 10  |

| Label                                                  | Training Sample Count |
|:-------------------------------------------------------|:----------------------|
| Contribution details not uploaded                      | 5                     |
| Contribution not reflected in account - Tier I         | 6                     |
| Contribution not reflected in account - Tier II        | 5                     |
| Delay in credit of contribution - Tier I               | 6                     |
| Delay in credit of contribution - Tier II              | 5                     |
| Delay in uploading contribution amount by Trustee Bank | 5                     |
| Incorrect Tier II contribution amount reflected        | 5                     |
| Incorrect contribution amount reflected                | 5                     |
| Incorrect contribution amount uploaded                 | 5                     |
| Incorrect contribution reflected - Tier I              | 6                     |
| Incorrect contribution reflected - Tier II             | 5                     |
| Others - Tier I                                        | 5                     |
| Others - Tier II                                       | 5                     |
| Tier II Contribution not reflected in account          | 5                     |
| Transaction ID not generated for the contribution file | 5                     |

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
| 0.0051 | 1    | 0.0988        | -               |
| 0.0513 | 10   | 0.1729        | -               |
| 0.1026 | 20   | 0.131         | -               |
| 0.1538 | 30   | 0.1142        | -               |
| 0.2051 | 40   | 0.0989        | -               |
| 0.2564 | 50   | 0.074         | -               |
| 0.3077 | 60   | 0.0608        | -               |
| 0.3590 | 70   | 0.0526        | -               |
| 0.4103 | 80   | 0.0608        | -               |
| 0.4615 | 90   | 0.0564        | -               |
| 0.5128 | 100  | 0.0569        | -               |
| 0.5641 | 110  | 0.0533        | -               |
| 0.6154 | 120  | 0.0516        | -               |
| 0.6667 | 130  | 0.0452        | -               |
| 0.7179 | 140  | 0.0406        | -               |
| 0.7692 | 150  | 0.0468        | -               |
| 0.8205 | 160  | 0.0481        | -               |
| 0.8718 | 170  | 0.0447        | -               |
| 0.9231 | 180  | 0.0471        | -               |
| 0.9744 | 190  | 0.0484        | -               |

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