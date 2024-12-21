# Catching Common Vulnerabilities with Code Language Models

This repository contains the code for the paper "Catching Common Vulnerabilities with Code Language Models" by Anonymous Authors.

## Research Questions

This paper addresses two main research questions:

1. RQ1: How do different code-LMs perform for each of the most common vulnerability types?
2. RQ2: How does code-LM performance change when incrementally including more of the most common vulnerability types in the dataset?

## Repository Structure

- `training/`: Contains the code for fine-tuning the language models on the vulnerability datasets.
- `inference/`: Includes the code for performing inference using the fine-tuned models.

**Note:** Due to size limitations on GitHub, the pre-trained models and datasets used in this project are provided separately. Please refer to the instructions below for accessing and using these resources.

## Models Used

This study compares the effectiveness of using CWE-specific and cumulative subsets of training data on three pre-trained code language models:

| Model Name | Abbreviation | Parameters | Architecture | Approach |
|------------|--------------|------------|--------------|----------|
| [CodeT5](https://huggingface.co/Salesforce/codet5-small) | CT5 | 60M | Encoder-Decoder | Fine-tuning |
| [CodeBERT](https://huggingface.co/microsoft/codebert-base) | CB | 125M | Encoder | Fine-tuning |
| [UnixCoder](https://huggingface.co/microsoft/unixcoder-base) | UC | 125M | Encoder | Fine-tuning |

## Pre-trained models and datasets:
- Fine-tuned code LMs are available from [here](https://drive.google.com/drive/folders/1wBVmRHghSiFXBKS2KU-CnA6wZezuFmMF?usp=sharing).
- Datasets are available from [here](https://drive.google.com/drive/folders/1ki37wIXczktydHkW3Wmih852FAefatki?usp=sharing).

The dataset formatting for both RQs: 
- $`D_{i,train}`$: pv_train_{_i_}.json
- $`D_{i,test}`$: pv_test_{_i_}.json
- $`D_{test,i}^{comp}`$: pv_test_all_{_i_}.json
- $`D_{train,n}^{cum}`$: pv_train_top_{_n_}.json
- $`D_{test,n}^{cum}`$: pv_test_top_{_n_}.json
- $`D_{test,all,n}^{cum}`$: pv_TOP_test_all_{_n_}.json
- $`D_{test,all}`$: pv_test_all_cwe.json

## Fine-tune the language models:
To fine-tune the model, navigate to the `training/` directory. Run the fine-tuning script: 

```bash
bash run.sh
```

Adapt the script according to your requirements. This is assuming that fine-tuning is performed through [slurm](https://slurm.schedmd.com/documentation.html). 

However, if it is performed without slurm (i.e., all-time access to GPU), one can execute:

```bash
python training/finetune.py <arg_1>...<arg_n>
``` 
Please refer to the script for the complete arguments. Note that for [codet5](https://huggingface.co/Salesforce/codet5-small), the finetuning code is different `training/finetune_t5.py`, but the arguments are the same.

## Perform inference and evaluation:
Once the model has been fine-tuned (or using [our](https://drive.google.com/drive/folders/1wBVmRHghSiFXBKS2KU-CnA6wZezuFmMF?usp=sharing) fine-tuned model), one can run the inference script (under `inference/` directory) to perform both the inference and evaluation: 

```bash
bash run.sh
``` 

One might need to adapt the script accordingly for the correct location of the dataset and model. Again, this assumes that GPUs are accessible through slurm. If not, running the inference script directly is enough:

```bash
python inference/test.py <arg_1>...<arg_n>
``` 
Please refer to the script for the complete arguments. Similar to the fine-tuning, codet5's inference code is different: `test_t5.py`.

The evaluation results will be generated automatically for each model.

## Results and Performance
### RQ1 - Performance on Each of the Top 10 CWEs
When models are trained on a single, common vulnerability type (CWE), they achieve higher recall and F1 scores for that specific CWE. However, their performance decreases when tested on more diverse vulnerability sets. In particular, it is challenging to correctly identify a specific class of vulnerability in a dataset containing all types of vulnerabilities, as evidenced by significant drops in precision when models are evaluated on comprehensive test sets.
Some CWEs, like CWE-119 or CWE-20, provide patterns that also help with detecting other vulnerabilities, while others (i.e., CWE-190, CWE-703) remain more isolated and do not easily transfer their learned patterns beyond their own type.

### RQ2 - Incrementally Including More CWEs
As more common vulnerability types are incrementally included in the training set, models initially detect more true positives, suggesting greater versatility. However, these improvements are not limitless. After a certain point, performance gains plateau or decline, indicating that too many vulnerability types can overwhelm the model, diminishing its per-type recall.

While expanding coverage may enhance generalization and precision, it also reduces the model's specialization and accuracy for individual vulnerabilities, revealing a fundamental trade-off between broad coverage and per-type detection quality.
Our 10-CWE cumulative models outperform PrimeVul in terms of F1 score, demonstrating that training on multiple well-chosen CWEs can improve upon established baselines.

## Output Analysis
The pt files (output from the inference) can be analyzed using [this](https://github.com/syafiq/commonvul/blob/main/inference/calculate.ipynb) jupyter notebook, i.e., the one that is used in the paper.
