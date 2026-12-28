# indobert-hoax-news-classification
# Indonesian Hoax News Classification Using IndoBERT

This repository contains the experimental code, configurations, and evaluation results for Indonesian hoax news classification using IndoBERT. This research investigates the effects of Label Smoothing and Gradient Accumulation during model fine-tuning.

The experiments compare four configurations to evaluate their performance in classifying Indonesian news headlines into factual and hoax categories.
## Research Information

**Research Title:** Indonesian Hoax News Classification
**Research Focus:** Natural Language Processing (NLP) and Deep Learning
**Pretrained Model:** `indobenchmark/indobert-base-p1`
**Author:** Aditiya Arif Firmansyah
**Institution:** Informatics Study Program, STMIK IKMI Cirebon, Indonesia

## Dataset
This study uses the *Deteksi Berita Hoaks Indo Dataset*, originally obtained from Kaggle.
- **Dataset source:** [Deteksi Berita Hoaks Indo Dataset](https://www.kaggle.com/datasets/mochamadabdulazis/deteksi-berita-hoaks-indo-dataset  )
- **Data type:** Indonesian news headlines
- **Classification labels:**
  - `0` = Factual news
  - `1` = Hoax news
- **Final dataset size:** 23,622 headlines

The dataset consists of news collected from four sources:

- TurnBackHoax
- ANTARA News
- Kompas
- Detik

The model uses news headlines (`judul`) as its input text.

**Dataset availability:** The original dataset is publicly available on Kaggle. The preprocessed dataset used in the experiments is not redistributed in this repository.

## Data Preprocessing

The preprocessing procedure includes:

1. Removing explicit label-related markers from news headlines.
2. Removing empty headlines.
3. Normalizing headlines for duplicate detection.
4. Removing duplicate headlines.
5. Preparing the final dataset for IndoBERT tokenization.

The final dataset contains 23,622 headlines:

- Factual news: 11,989
- Hoax news: 11,633

The data was divided using stratified sampling:

| Subset | Number of Samples | Proportion |
|---|---:|---:|
| Training | 16,534 | 70% |
| Validation | 2,363 | 10% |
| Testing | 4,725 | 20% |
| **Total** | **23,622** | **100%** |

The maximum sequence length was set to 128 tokens.

## Experimental Configurations

Four experimental scenarios were evaluated using a 2 × 2 configuration framework.

| Scenario | Label Smoothing | Gradient Accumulation |
|---|---:|---:|
| Scenario 1: Baseline | 0.0 | 1 |
| Scenario 2: Label Smoothing | 0.1 | 1 |
| Scenario 3: Gradient Accumulation | 0.0 | 2 |
| Scenario 4: Combined | 0.1 | 2 |

### Common Training Parameters

| Parameter | Value |
|---|---|
| Pretrained model | IndoBERT Base P1 |
| Learning rate | 2e-5 |
| Micro-batch size | 8 |
| Weight decay | 0.01 |
| Maximum epochs | 3 |
| Early stopping patience | 1 |
| Maximum sequence length | 128 |
| Random seeds | 42, 123, 456 |
| Best model selection | Minimum validation loss |

Gradient Accumulation with two steps results in an effective batch size of 16, compared with 8 in the baseline configuration.

## Experimental Results

The following table presents the mean performance across three random seeds. Standard deviations are reported to describe variation across runs.

| Scenario | Accuracy (%) | Macro-F1 (%) |
|---|---:|---:|
| Baseline | 96.57 ± 0.59 | 96.57 ± 0.60 |
| Label Smoothing | 96.69 ± 0.54 | 96.69 ± 0.54 |
| Gradient Accumulation | 96.11 ± 0.10 | 96.10 ± 0.10 |
| Combined | **97.00 ± 0.22** | **97.00 ± 0.22** |

The combined configuration achieved the highest mean Accuracy and Macro-F1 among the four experimental configurations.

These results are descriptive and specific to the dataset and experimental settings used in this study.

## Evaluation Metrics

The model was evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Macro-F1

Macro-F1 represents the unweighted average of the F1-scores of the factual and hoax classes.


## Reproducibility

The experiments were conducted using IndoBERT with the same training and evaluation settings across the four configurations.

Three random seeds (42, 123, and 456) were used to evaluate performance variation across experimental runs.

To reproduce the experiments:

1. Clone this repository.
2. Install the required dependencies.
3. Prepare the dataset according to the dataset information above.
4. Configure the experimental settings.
5. Run the training and evaluation scripts.

The exact execution commands and dependency versions should be provided in accordance with the actual implementation files in this repository.

## Research Limitations

An important limitation of the dataset is the strong association between news sources and class labels.

All hoax samples originate from TurnBackHoax, whereas factual samples originate from ANTARA News, Kompas, and Detik.

Consequently, the model may learn source-related characteristics, such as writing style, vocabulary, and headline structure, in addition to semantic characteristics associated with the class labels.

This study does not perform source-held-out or cross-source evaluation. Therefore, the reported results should not be interpreted as evidence of generalization to unseen news sources.

