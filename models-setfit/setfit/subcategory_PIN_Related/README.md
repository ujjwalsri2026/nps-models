---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: I have not received my PIN mailer even after 15 days
- text: received PIN mailer but unable to read the PIN
- text: login PIN not available after account creation
- text: IPIN not received after PRAN registration
- text: unable to proceed as OTP is not delivered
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
- **Number of Classes:** 9 classes
<!-- - **Training Dataset:** [Unknown](https://huggingface.co/datasets/unknown) -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Repository:** [SetFit on GitHub](https://github.com/huggingface/setfit)
- **Paper:** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)
- **Blogpost:** [SetFit: Efficient Few-Shot Learning Without Prompts](https://huggingface.co/blog/setfit)

### Model Labels
| Label                                             | Examples                                                                                                                                                                           |
|:--------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PIN Not Legible                                   | <ul><li>'printed PIN is not readable on mailer'</li><li>'PIN on mailer is unclear and damaged'</li><li>'PIN characters not visible properly on letter'</li></ul>                   |
| PIN Mailer Not Received                           | <ul><li>'PIN mailer not received at my address'</li><li>'PIN courier not delivered to registered address'</li><li>'PIN sent by post but not received'</li></ul>                    |
| One Time Password (OTP) not received              | <ul><li>'OTP not received on registered mobile number'</li><li>'one time password not coming for verification'</li><li>'OTP not received for login authentication'</li></ul>       |
| T-Pin/I-Pin not received                          | <ul><li>'IPIN not received after PRAN registration'</li><li>'TPIN not received for account access'</li><li>'internet PIN not generated after request'</li></ul>                    |
| Request for I-Pin re-issue not initiated by PAO   | <ul><li>'I-Pin reissue request pending at PAO'</li><li>'PAO has not processed IPIN reissue request'</li><li>'internet PIN reissue pending with PAO office'</li></ul>               |
| Request for I-Pin reissue not initiated by POP-SP | <ul><li>'I-Pin reissue request pending with POP-SP'</li><li>'POP service provider not processing IPIN reissue'</li><li>'internet PIN reissue pending with POP-SP office'</li></ul> |
| Request for T-Pin re-issue not initiated by PAO   | <ul><li>'T-Pin reissue request pending at PAO'</li><li>'PAO has not processed TPIN reissue request'</li><li>'transaction PIN reissue pending with PAO office'</li></ul>            |
| Request for T-Pin reissue not initiated by POP-SP | <ul><li>'T-Pin reissue request pending with POP-SP'</li><li>'POP service provider not processing TPIN reissue'</li><li>'transaction PIN reissue pending with POP-SP'</li></ul>     |
| Others                                            | <ul><li>'PIN related issue requiring assistance'</li><li>'PIN locked due to multiple wrong attempts'</li><li>'PIN reset not working on portal'</li></ul>                           |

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
preds = model("IPIN not received after PRAN registration")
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
| Word count   | 3   | 6.4062 | 11  |

| Label                                             | Training Sample Count |
|:--------------------------------------------------|:----------------------|
| One Time Password (OTP) not received              | 14                    |
| Others                                            | 6                     |
| PIN Mailer Not Received                           | 10                    |
| PIN Not Legible                                   | 7                     |
| Request for I-Pin re-issue not initiated by PAO   | 5                     |
| Request for I-Pin reissue not initiated by POP-SP | 5                     |
| Request for T-Pin re-issue not initiated by PAO   | 5                     |
| Request for T-Pin reissue not initiated by POP-SP | 5                     |
| T-Pin/I-Pin not received                          | 7                     |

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
| 0.0063 | 1    | 0.1312        | -               |
| 0.0625 | 10   | 0.1217        | -               |
| 0.125  | 20   | 0.1283        | -               |
| 0.1875 | 30   | 0.0903        | -               |
| 0.25   | 40   | 0.0562        | -               |
| 0.3125 | 50   | 0.0658        | -               |
| 0.375  | 60   | 0.0401        | -               |
| 0.4375 | 70   | 0.0314        | -               |
| 0.5    | 80   | 0.0329        | -               |
| 0.5625 | 90   | 0.0226        | -               |
| 0.625  | 100  | 0.025         | -               |
| 0.6875 | 110  | 0.0339        | -               |
| 0.75   | 120  | 0.0234        | -               |
| 0.8125 | 130  | 0.0243        | -               |
| 0.875  | 140  | 0.0324        | -               |
| 0.9375 | 150  | 0.0263        | -               |
| 1.0    | 160  | 0.0363        | -               |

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