---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: unauthorized personal details update in my PRAN
- text: where is my Tier I change request in process
- text: Tier I change request submission rejected by nodal office
- text: investment option modified without my approval
- text: personal details updated incorrectly after change request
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
- **Number of Classes:** 21 classes
<!-- - **Training Dataset:** [Unknown](https://huggingface.co/datasets/unknown) -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Repository:** [SetFit on GitHub](https://github.com/huggingface/setfit)
- **Paper:** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)
- **Blogpost:** [SetFit: Efficient Few-Shot Learning Without Prompts](https://huggingface.co/blog/setfit)

### Model Labels
| Label                                                                  | Examples                                                                                                                                                                                              |
|:-----------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nodal office not accepting change request - Tier I                     | <ul><li>'Nodal office not accepting my Tier I change request'</li><li>'Tier I change request rejected by nodal office'</li><li>'PAO DDO not approving Tier I modification request'</li></ul>          |
| Nodal office not accepting change request - Tier II                    | <ul><li>'Nodal office not accepting my Tier II change request'</li><li>'Tier II change request rejected by nodal office'</li><li>'PAO DDO not approving Tier II modification request'</li></ul>       |
| Status of Change Request - Tier I                                      | <ul><li>'please share status of my Tier I change request'</li><li>'Tier I change request status pending for long time'</li><li>'Tier I modification request submitted but no status update'</li></ul> |
| Status of Change Request - Tier II                                     | <ul><li>'please share status of my Tier II change request'</li><li>'Tier II change request status pending for long time'</li><li>'Tier II modification request submitted but no update'</li></ul>     |
| Change request processed incorrectly - Tier I                          | <ul><li>'Tier I change request processed with incorrect details'</li><li>'Tier I details updated wrongly after change request'</li><li>'Tier I modification done with wrong information'</li></ul>    |
| Change request processed incorrectly - Tier II                         | <ul><li>'Tier II change request processed with incorrect details'</li><li>'Tier II details updated wrongly after change request'</li><li>'Tier II modification done with wrong information'</li></ul> |
| Change request updated incorrectly - Personal                          | <ul><li>'personal details updated incorrectly after change request'</li><li>'name date of birth updated wrongly in account'</li><li>'address changed incorrectly in account'</li></ul>                |
| Change request updated incorrectly - Employment                        | <ul><li>'employment details updated incorrectly after change request'</li><li>'employer information changed wrongly in account'</li><li>'designation department updated incorrectly'</li></ul>        |
| Change request updated incorrectly - Nomination                        | <ul><li>'nominee details updated incorrectly after change request'</li><li>'wrong nominee added after change request approval'</li><li>'nomination information modified wrongly in account'</li></ul> |
| Change request updated incorrectly - Scheme Setup                      | <ul><li>'scheme preference updated incorrectly after change'</li><li>'investment option changed wrongly in account'</li><li>'wrong scheme selected after modification request'</li></ul>              |
| Change request given but not updated in account - Personal             | <ul><li>'personal details change request given but not updated'</li><li>'name address change submitted but not reflected'</li><li>'personal information change pending for months'</li></ul>          |
| Change request given but not updated in account - Employment           | <ul><li>'employment details change request given but not updated'</li><li>'employer information change pending in system'</li><li>'employment modification given but not reflected'</li></ul>         |
| Change request given but not updated in account - Nomination           | <ul><li>'nominee change request given but not updated in account'</li><li>'nomination modification submitted but still pending'</li><li>'nominee details change given but not updated'</li></ul>      |
| Change request given but not updated in account - Scheme Setup         | <ul><li>'scheme change request given but not updated'</li><li>'investment option change submitted but not reflected'</li><li>'scheme preference modification given but pending'</li></ul>             |
| Change in subscriber details without subscriber consent - Personal     | <ul><li>'personal details changed in my account without my consent'</li><li>'unauthorized change in my name or address'</li><li>'personal information modified without my approval'</li></ul>         |
| Change in subscriber details without subscriber consent - Nomination   | <ul><li>'nominee changed in my account without my consent'</li><li>'unauthorized nomination modification in my PRAN'</li><li>'nominee details altered without my approval'</li></ul>                  |
| Change in subscriber details without subscriber consent - Switch Units | <ul><li>'investment units switched without my consent'</li><li>'unauthorized change in my investment units'</li><li>'fund units changed without my approval'</li></ul>                                |
| Change in subscriber details without subscriber consent - Scheme Setup | <ul><li>'scheme changed without my consent in NPS account'</li><li>'investment option modified without my approval'</li><li>'scheme preference altered without my permission'</li></ul>               |
| Change in signature/photograph request not updated                     | <ul><li>'signature change request submitted but not updated'</li><li>'photograph update request pending in system'</li><li>'signature photo modification not processed'</li></ul>                     |
| Others - Tier I                                                        | <ul><li>'Tier I change request issue requiring assistance'</li><li>'Tier I modification problem needs resolution'</li><li>'Tier I account change request related grievance'</li></ul>                 |
| Others - Tier II                                                       | <ul><li>'Tier II change request issue requiring assistance'</li><li>'Tier II modification problem needs resolution'</li><li>'Tier II account change request related grievance'</li></ul>              |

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
preds = model("where is my Tier I change request in process")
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
| Word count   | 4   | 6.9292 | 9   |

| Label                                                                  | Training Sample Count |
|:-----------------------------------------------------------------------|:----------------------|
| Change in signature/photograph request not updated                     | 5                     |
| Change in subscriber details without subscriber consent - Nomination   | 5                     |
| Change in subscriber details without subscriber consent - Personal     | 6                     |
| Change in subscriber details without subscriber consent - Scheme Setup | 5                     |
| Change in subscriber details without subscriber consent - Switch Units | 5                     |
| Change request given but not updated in account - Employment           | 5                     |
| Change request given but not updated in account - Nomination           | 5                     |
| Change request given but not updated in account - Personal             | 6                     |
| Change request given but not updated in account - Scheme Setup         | 5                     |
| Change request processed incorrectly - Tier I                          | 6                     |
| Change request processed incorrectly - Tier II                         | 5                     |
| Change request updated incorrectly - Employment                        | 5                     |
| Change request updated incorrectly - Nomination                        | 5                     |
| Change request updated incorrectly - Personal                          | 6                     |
| Change request updated incorrectly - Scheme Setup                      | 5                     |
| Nodal office not accepting change request - Tier I                     | 6                     |
| Nodal office not accepting change request - Tier II                    | 5                     |
| Others - Tier I                                                        | 5                     |
| Others - Tier II                                                       | 5                     |
| Status of Change Request - Tier I                                      | 7                     |
| Status of Change Request - Tier II                                     | 6                     |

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
| 0.0035 | 1    | 0.1353        | -               |
| 0.0353 | 10   | 0.1489        | -               |
| 0.0707 | 20   | 0.131         | -               |
| 0.1060 | 30   | 0.0949        | -               |
| 0.1413 | 40   | 0.0903        | -               |
| 0.1767 | 50   | 0.0657        | -               |
| 0.2120 | 60   | 0.0445        | -               |
| 0.2473 | 70   | 0.0436        | -               |
| 0.2827 | 80   | 0.0425        | -               |
| 0.3180 | 90   | 0.0434        | -               |
| 0.3534 | 100  | 0.0327        | -               |
| 0.3887 | 110  | 0.029         | -               |
| 0.4240 | 120  | 0.0304        | -               |
| 0.4594 | 130  | 0.026         | -               |
| 0.4947 | 140  | 0.0346        | -               |
| 0.5300 | 150  | 0.0303        | -               |
| 0.5654 | 160  | 0.028         | -               |
| 0.6007 | 170  | 0.0363        | -               |
| 0.6360 | 180  | 0.0381        | -               |
| 0.6714 | 190  | 0.0284        | -               |
| 0.7067 | 200  | 0.0409        | -               |
| 0.7420 | 210  | 0.0289        | -               |
| 0.7774 | 220  | 0.033         | -               |
| 0.8127 | 230  | 0.019         | -               |
| 0.8481 | 240  | 0.0324        | -               |
| 0.8834 | 250  | 0.0267        | -               |
| 0.9187 | 260  | 0.0392        | -               |
| 0.9541 | 270  | 0.0236        | -               |
| 0.9894 | 280  | 0.0203        | -               |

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