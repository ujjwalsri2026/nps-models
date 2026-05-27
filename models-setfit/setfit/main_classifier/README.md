---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: tier 2 contribution not reflected
- text: partial withdrawal request not initiated
- text: alert messages stopped suddenly
- text: CHANGE REQUEST NOT UPDATED
- text: personal details modification not processed by nodal office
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
- **Number of Classes:** 13 classes
<!-- - **Training Dataset:** [Unknown](https://huggingface.co/datasets/unknown) -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Repository:** [SetFit on GitHub](https://github.com/huggingface/setfit)
- **Paper:** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)
- **Blogpost:** [SetFit: Efficient Few-Shot Learning Without Prompts](https://huggingface.co/blog/setfit)

### Model Labels
| Label                                            | Examples                                                                                                                                                                                                 |
|:-------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Withdrawal                                       | <ul><li>'withdrawal amount not received in bank account'</li><li>'withdrawal request pending for long time'</li><li>'money not credited after withdrawal approval'</li></ul>                             |
| PRAN Related                                     | <ul><li>'PRAN card not received at communication address'</li><li>'physical PRAN card missing courier not delivered'</li><li>'PRAN not allotted registration pending since long'</li></ul>               |
| Contribution related                             | <ul><li>'contribution amount not reflecting in account'</li><li>'payment deducted from salary but not credited to NPS'</li><li>'incorrect contribution amount shown in statement'</li></ul>              |
| PIN Related                                      | <ul><li>'OTP not received on registered mobile number'</li><li>'one time password not coming for login'</li><li>'OTP expired before I could enter it'</li></ul>                                          |
| Transaction Statement related                    | <ul><li>'transaction statement not received'</li><li>'monthly statement not received on email'</li><li>'annual statement not generated'</li></ul>                                                        |
| Processing of change request by the Nodal Office | <ul><li>'change request submitted but not updated in account'</li><li>'personal details modification not processed by nodal office'</li><li>'address change request pending with nodal office'</li></ul> |
| Email/SMS alerts                                 | <ul><li>'SMS alerts not received on registered mobile'</li><li>'email notifications not received for transactions'</li><li>'transaction alert not coming after contribution'</li></ul>                   |
| Information                                      | <ul><li>'how to open NPS account'</li><li>'procedure for NPS registration'</li><li>'how to withdraw from tier 1 account'</li></ul>                                                                       |
| Tier II                                          | <ul><li>'tier 2 account not activated'</li><li>'unable to activate tier 2 account'</li><li>'tier 2 account balance not showing'</li></ul>                                                                |
| UPS Related - Enquiry                            | <ul><li>'information about UPS scheme'</li><li>'how to migrate from NPS to UPS'</li><li>'UPS registration procedure'</li></ul>                                                                           |
| UPS Related - Grievance                          | <ul><li>'UPS registration failed during submission'</li><li>'UPS migration from NPS not processed'</li><li>'UPS contribution upload failed with error'</li></ul>                                         |
| Against NPS Trust                                | <ul><li>'complaint against NPS trust service quality'</li><li>'grievance regarding NPS trust policies'</li><li>'NPS trust not responding to my complaints'</li></ul>                                     |
| Against PFRDA                                    | <ul><li>'complaint against PFRDA regulations'</li><li>'grievance against PFRDA policies'</li><li>'PFRDA not addressing my complaint'</li></ul>                                                           |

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
preds = model("CHANGE REQUEST NOT UPDATED")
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
| Word count   | 3   | 5.5681 | 10  |

| Label                                            | Training Sample Count |
|:-------------------------------------------------|:----------------------|
| Against NPS Trust                                | 15                    |
| Against PFRDA                                    | 15                    |
| Contribution related                             | 22                    |
| Email/SMS alerts                                 | 19                    |
| Information                                      | 21                    |
| PIN Related                                      | 24                    |
| PRAN Related                                     | 24                    |
| Processing of change request by the Nodal Office | 22                    |
| Tier II                                          | 18                    |
| Transaction Statement related                    | 18                    |
| UPS Related - Enquiry                            | 17                    |
| UPS Related - Grievance                          | 17                    |
| Withdrawal                                       | 25                    |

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
| 0.0016 | 1    | 0.2305        | -               |
| 0.0156 | 10   | 0.1903        | -               |
| 0.0311 | 20   | 0.1779        | -               |
| 0.0467 | 30   | 0.1633        | -               |
| 0.0622 | 40   | 0.1493        | -               |
| 0.0778 | 50   | 0.1452        | -               |
| 0.0933 | 60   | 0.1343        | -               |
| 0.1089 | 70   | 0.1124        | -               |
| 0.1244 | 80   | 0.0985        | -               |
| 0.1400 | 90   | 0.0856        | -               |
| 0.1555 | 100  | 0.063         | -               |
| 0.1711 | 110  | 0.0757        | -               |
| 0.1866 | 120  | 0.0537        | -               |
| 0.2022 | 130  | 0.0463        | -               |
| 0.2177 | 140  | 0.039         | -               |
| 0.2333 | 150  | 0.0377        | -               |
| 0.2488 | 160  | 0.0379        | -               |
| 0.2644 | 170  | 0.0326        | -               |
| 0.2799 | 180  | 0.0301        | -               |
| 0.2955 | 190  | 0.0356        | -               |
| 0.3110 | 200  | 0.0185        | -               |
| 0.3266 | 210  | 0.014         | -               |
| 0.3421 | 220  | 0.0235        | -               |
| 0.3577 | 230  | 0.0168        | -               |
| 0.3733 | 240  | 0.015         | -               |
| 0.3888 | 250  | 0.0115        | -               |
| 0.4044 | 260  | 0.0184        | -               |
| 0.4199 | 270  | 0.0141        | -               |
| 0.4355 | 280  | 0.0075        | -               |
| 0.4510 | 290  | 0.023         | -               |
| 0.4666 | 300  | 0.0071        | -               |
| 0.4821 | 310  | 0.0119        | -               |
| 0.4977 | 320  | 0.0096        | -               |
| 0.5132 | 330  | 0.0118        | -               |
| 0.5288 | 340  | 0.0091        | -               |
| 0.5443 | 350  | 0.0116        | -               |
| 0.5599 | 360  | 0.0136        | -               |
| 0.5754 | 370  | 0.0062        | -               |
| 0.5910 | 380  | 0.011         | -               |
| 0.6065 | 390  | 0.0069        | -               |
| 0.6221 | 400  | 0.0158        | -               |
| 0.6376 | 410  | 0.0138        | -               |
| 0.6532 | 420  | 0.0089        | -               |
| 0.6687 | 430  | 0.0261        | -               |
| 0.6843 | 440  | 0.0098        | -               |
| 0.6998 | 450  | 0.0046        | -               |
| 0.7154 | 460  | 0.0071        | -               |
| 0.7309 | 470  | 0.0056        | -               |
| 0.7465 | 480  | 0.0069        | -               |
| 0.7621 | 490  | 0.0061        | -               |
| 0.7776 | 500  | 0.0037        | -               |
| 0.7932 | 510  | 0.006         | -               |
| 0.8087 | 520  | 0.0037        | -               |
| 0.8243 | 530  | 0.0082        | -               |
| 0.8398 | 540  | 0.0071        | -               |
| 0.8554 | 550  | 0.0032        | -               |
| 0.8709 | 560  | 0.0073        | -               |
| 0.8865 | 570  | 0.0033        | -               |
| 0.9020 | 580  | 0.0082        | -               |
| 0.9176 | 590  | 0.0041        | -               |
| 0.9331 | 600  | 0.003         | -               |
| 0.9487 | 610  | 0.0034        | -               |
| 0.9642 | 620  | 0.0029        | -               |
| 0.9798 | 630  | 0.017         | -               |
| 0.9953 | 640  | 0.0073        | -               |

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