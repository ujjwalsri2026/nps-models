---
tags:
- setfit
- sentence-transformers
- text-classification
- generated_from_setfit_trainer
widget:
- text: procedure to upload Tier I contribution file
- text: Tier I exit procedure information
- text: documents required for NPS registration
- text: steps to update Tier I account information
- text: account modification procedure in NPS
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
- **Number of Classes:** 25 classes
<!-- - **Training Dataset:** [Unknown](https://huggingface.co/datasets/unknown) -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Repository:** [SetFit on GitHub](https://github.com/huggingface/setfit)
- **Paper:** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)
- **Blogpost:** [SetFit: Efficient Few-Shot Learning Without Prompts](https://huggingface.co/blog/setfit)

### Model Labels
| Label                                                   | Examples                                                                                                                                                                     |
|:--------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Procedure to Open NPS account/NPS information           | <ul><li>'how to open NPS account online'</li><li>'NPS account opening procedure and documents required'</li><li>'steps to register for NPS'</li></ul>                        |
| Procedure to Open eNPS account/eNPS related             | <ul><li>'how to open eNPS account online'</li><li>'online NPS registration process through eNPS'</li><li>'eNPS account opening steps for private sector'</li></ul>           |
| Procedure to withdraw Tier I amount                     | <ul><li>'procedure to withdraw Tier I amount from NPS'</li><li>'Tier I withdrawal rules and process'</li><li>'how Tier I withdrawal works and eligibility'</li></ul>         |
| Procedure to withdraw Tier II amount                    | <ul><li>'procedure to withdraw Tier II amount from NPS'</li><li>'Tier II withdrawal process and steps'</li><li>'how Tier II withdrawal works'</li></ul>                      |
| Procedure to withdraw from Tier 1 account               | <ul><li>'Tier I withdrawal procedure from NPS'</li><li>'how to withdraw from Tier I NPS account'</li><li>'Tier I exit process and conditions'</li></ul>                      |
| Procedure to view Transaction Statement                 | <ul><li>'how to view transaction statement online'</li><li>'procedure to download SOT from NPS portal'</li><li>'steps to access transaction statement'</li></ul>             |
| Procedure for Change/Modification in Subscriber Account | <ul><li>'procedure to change subscriber details in NPS'</li><li>'how to modify personal details in NPS account'</li><li>'steps to update NPS account information'</li></ul>  |
| Procedure for Inter Sector Shifting of Subscriber       | <ul><li>'inter sector shifting procedure for NPS'</li><li>'how to shift PRAN between government sectors'</li><li>'state to central PRAN transfer process'</li></ul>          |
| Procedure for shifting of PRAN                          | <ul><li>'procedure for shifting PRAN to new employer'</li><li>'how to shift PRAN account to different office'</li><li>'PRAN shifting steps and documents required'</li></ul> |
| IPIN/TPIN - Procedure to access                         | <ul><li>'procedure to access IPIN and TPIN'</li><li>'how to generate IPIN TPIN for NPS'</li><li>'steps to get IPIN TPIN for login'</li></ul>                                 |
| CRA Charges related - Tier I                            | <ul><li>'Tier I CRA charges information and details'</li><li>'charges applicable for Tier I NPS account'</li><li>'Tier I NPS fee details and structure'</li></ul>            |
| CRA Charges related - Tier II                           | <ul><li>'Tier II CRA charges information and details'</li><li>'charges applicable for Tier II NPS account'</li><li>'Tier II NPS fee details and structure'</li></ul>         |
| PIN Related                                             | <ul><li>'PIN related information and procedure'</li><li>'how PIN system works in NPS'</li><li>'general PIN usage information'</li></ul>                                      |
| Status of PRAN application                              | <ul><li>'how to check PRAN application status'</li><li>'PRAN registration status procedure'</li><li>'where to check PRAN allotment status'</li></ul>                         |
| Tier II related                                         | <ul><li>'general information about Tier II NPS account'</li><li>'Tier II account related information'</li><li>'basic details of Tier II NPS account'</li></ul>               |
| Tier II Information                                     | <ul><li>'detailed information about Tier II account'</li><li>'Tier II investment options information'</li><li>'features of Tier II NPS account'</li></ul>                    |
| Procedure to upload contribution files - Tier I         | <ul><li>'procedure to upload Tier I contribution file'</li><li>'steps for Tier I contribution file upload'</li><li>'how to upload contribution file for Tier I'</li></ul>    |
| Procedure to upload contribution files - Tier II        | <ul><li>'procedure to upload Tier II contribution file'</li><li>'steps for Tier II contribution file upload'</li><li>'how to upload Tier II contribution file'</li></ul>     |
| Change request/Modification in the account - Tier I     | <ul><li>'procedure for Tier I change request in NPS'</li><li>'how to modify Tier I account details'</li><li>'Tier I account modification process and steps'</li></ul>        |
| Change request/Modification in the account - Tier II    | <ul><li>'procedure for Tier II change request in NPS'</li><li>'how to modify Tier II account details'</li><li>'Tier II account modification process and steps'</li></ul>     |
| Transaction Statement related - Tier I                  | <ul><li>'information about Tier I transaction statement'</li><li>'how Tier I statement works in NPS'</li><li>'Tier I statement availability information'</li></ul>           |
| Transaction Statement related - Tier II                 | <ul><li>'information about Tier II transaction statement'</li><li>'how Tier II statement works in NPS'</li><li>'Tier II statement availability information'</li></ul>        |
| Others - Tier I                                         | <ul><li>'general information related to Tier I NPS'</li><li>'Tier I related query and guidance'</li><li>'Tier I information assistance needed'</li></ul>                     |
| Others - Tier II                                        | <ul><li>'general information related to Tier II NPS'</li><li>'Tier II related query and guidance'</li><li>'Tier II information assistance needed'</li></ul>                  |
| Others                                                  | <ul><li>'general NPS information query'</li><li>'guidance required regarding NPS procedures'</li><li>'information related to NPS account'</li></ul>                          |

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
preds = model("Tier I exit procedure information")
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
| Word count   | 3   | 6.0159 | 8   |

| Label                                                   | Training Sample Count |
|:--------------------------------------------------------|:----------------------|
| CRA Charges related - Tier I                            | 5                     |
| CRA Charges related - Tier II                           | 5                     |
| Change request/Modification in the account - Tier I     | 5                     |
| Change request/Modification in the account - Tier II    | 5                     |
| IPIN/TPIN - Procedure to access                         | 5                     |
| Others                                                  | 5                     |
| Others - Tier I                                         | 5                     |
| Others - Tier II                                        | 5                     |
| PIN Related                                             | 5                     |
| Procedure for Change/Modification in Subscriber Account | 5                     |
| Procedure for Inter Sector Shifting of Subscriber       | 5                     |
| Procedure for shifting of PRAN                          | 5                     |
| Procedure to Open NPS account/NPS information           | 6                     |
| Procedure to Open eNPS account/eNPS related             | 5                     |
| Procedure to upload contribution files - Tier I         | 5                     |
| Procedure to upload contribution files - Tier II        | 5                     |
| Procedure to view Transaction Statement                 | 5                     |
| Procedure to withdraw Tier I amount                     | 5                     |
| Procedure to withdraw Tier II amount                    | 5                     |
| Procedure to withdraw from Tier 1 account               | 5                     |
| Status of PRAN application                              | 5                     |
| Tier II Information                                     | 5                     |
| Tier II related                                         | 5                     |
| Transaction Statement related - Tier I                  | 5                     |
| Transaction Statement related - Tier II                 | 5                     |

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
| 0.0032 | 1    | 0.1396        | -               |
| 0.0317 | 10   | 0.1042        | -               |
| 0.0635 | 20   | 0.1114        | -               |
| 0.0952 | 30   | 0.0703        | -               |
| 0.1270 | 40   | 0.0812        | -               |
| 0.1587 | 50   | 0.0439        | -               |
| 0.1905 | 60   | 0.0573        | -               |
| 0.2222 | 70   | 0.0461        | -               |
| 0.2540 | 80   | 0.0397        | -               |
| 0.2857 | 90   | 0.0361        | -               |
| 0.3175 | 100  | 0.0474        | -               |
| 0.3492 | 110  | 0.0383        | -               |
| 0.3810 | 120  | 0.0294        | -               |
| 0.4127 | 130  | 0.0237        | -               |
| 0.4444 | 140  | 0.028         | -               |
| 0.4762 | 150  | 0.0427        | -               |
| 0.5079 | 160  | 0.0318        | -               |
| 0.5397 | 170  | 0.034         | -               |
| 0.5714 | 180  | 0.0376        | -               |
| 0.6032 | 190  | 0.025         | -               |
| 0.6349 | 200  | 0.0267        | -               |
| 0.6667 | 210  | 0.036         | -               |
| 0.6984 | 220  | 0.0215        | -               |
| 0.7302 | 230  | 0.0278        | -               |
| 0.7619 | 240  | 0.0235        | -               |
| 0.7937 | 250  | 0.0094        | -               |
| 0.8254 | 260  | 0.0237        | -               |
| 0.8571 | 270  | 0.0201        | -               |
| 0.8889 | 280  | 0.0242        | -               |
| 0.9206 | 290  | 0.0158        | -               |
| 0.9524 | 300  | 0.0245        | -               |
| 0.9841 | 310  | 0.0282        | -               |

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