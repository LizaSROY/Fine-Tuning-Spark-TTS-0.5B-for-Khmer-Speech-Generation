# Fine-Tuning-Spark-TTS-0.5B-for-Khmer-Speech-Generation

# KhmerTTS: Fine-Tuning Spark-TTS 0.5B for Khmer Speech Generation

## Overview

KhmerTTS is a speech generation project that explores adapting the Spark-TTS 0.5B model to generate spoken Khmer from Khmer text.

The project uses the Khmer portion of the Google FLEURS dataset and Spark-TTS's BiCodec audio tokenizer to convert speech recordings into audio tokens for model fine-tuning. It also applies Khmer Unicode NFC normalization to help maintain consistent text representation.

The goal is to improve the model's ability to generate understandable Khmer speech from written Khmer sentences.

## Objectives

- Adapt a pretrained text-to-speech model to the Khmer language.
- Prepare Khmer speech-text data for Spark-TTS training.
- Apply Unicode normalization to Khmer text.
- Fine-tune the model using speech token sequences.
- Generate and listen to Khmer speech from text input.

## Model and Dataset

| Component | Details |
|---|---|
| Base model | Spark-TTS 0.5B |
| Model source | `unsloth/Spark-TTS-0.5B` |
| Dataset | Google FLEURS |
| Language configuration | `km_kh` |
| Audio sampling rate | 16 kHz |
| Audio tokenizer | Spark-TTS BiCodec |
| Text normalization | Unicode NFC |
| Fine-tuning method | Full fine-tuning |
| Training epochs | 5 |

## Methodology

### 1. Environment Setup
Install the required Python libraries, including Unsloth, Transformers, TRL, Datasets, and audio processing dependencies. Clone the Spark-TTS repository to access its BiCodec tokenizer.

### 2. Load the Pretrained Model
Load the Spark-TTS 0.5B model and tokenizer using Unsloth. The notebook uses full fine-tuning, updating all trainable model parameters rather than attaching LoRA adapters.

### 3. Dataset Preparation
Load the Khmer `km_kh` configuration from Google FLEURS.

The preprocessing pipeline:
- Resamples audio to 16 kHz.
- Normalizes Khmer text using Unicode NFC.
- Filters empty and overly long audio recordings.
- Converts speech recordings into global and semantic audio tokens using BiCodec.
- Combines Khmer text and audio tokens into the format expected by Spark-TTS.

### 4. Model Fine-Tuning
Fine-tune the pretrained model using the TRL `SFTTrainer`.

Training configuration:

| Parameter | Value |
|---|---:|
| Epochs | 5 |
| Learning rate | 0.0002 |
| Batch size per device | 2 |
| Gradient accumulation | 4 |
| Effective batch size (one GPU) | 8 |
| Optimizer | AdamW 8-bit |
| Scheduler | Cosine |
| Maximum sequence length | 2,048 |

### 5. Khmer Speech Generation
Provide a Khmer sentence as input. The model generates global and semantic audio tokens, which are decoded through the BiCodec tokenizer into a waveform.

The generated speech is saved as `khmer_output.wav` and can be played directly in the notebook.

### 6. Model Saving
Save the fine-tuned model and tokenizer to:

```text
spark_tts_khmer_0.5b/
```

Training checkpoints and logs are stored separately in:

```text
khmer_spark_tts_outputs/
```

## Project Structure

```text
KhmerTTS/
├── Spark_TTS_Khmer_Finetuning.ipynb
├── spark_tts_khmer_0.5b/
│   ├── model files
│   └── tokenizer files
├── khmer_spark_tts_outputs/
│   └── training checkpoints and logs
└── khmer_output.wav
```

*The model and output directories are generated after running the notebook.*

## Requirements

- Python
- PyTorch
- Google Colab or a compatible CUDA GPU environment
- Unsloth
- Hugging Face Transformers
- TRL
- Hugging Face Datasets
- SoundFile
- Spark-TTS BiCodec tokenizer

## How to Run

1. Open the notebook in Google Colab.
2. Select a GPU runtime.
3. Run the installation and repository setup cells.
4. Load the pretrained Spark-TTS model.
5. Prepare the Khmer FLEURS dataset.
6. Run the fine-tuning process.
7. Test Khmer speech generation using your own Khmer sentences.
8. Save the fine-tuned model and tokenizer.

## Evaluation and Future Improvements

The next stage of this project is to evaluate the generated speech against the original pretrained model.

Potential evaluation areas include:
- Khmer pronunciation and intelligibility.
- Word Error Rate (WER) using an appropriate Khmer ASR system.
- Speech naturalness and fluency.
- Human evaluation by native Khmer speakers.

Future improvements may include expanding the Khmer speech dataset, improving text normalization, experimenting with training configurations, and evaluating performance across different speakers and speaking styles.


