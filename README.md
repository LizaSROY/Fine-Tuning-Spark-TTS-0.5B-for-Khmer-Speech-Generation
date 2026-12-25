%%writefile README.md
# 🇰🇭 Khmer Text-to-Speech (TTS)

Fine-tuned Spark-TTS-0.5B model for generating natural Khmer speech from text.

## 📋 Overview

This project fine-tunes the Spark-TTS-0.5B model on the OpenSLR Khmer TTS dataset to generate high-quality Khmer speech. The model uses LoRA (Low-Rank Adaptation) for efficient training and includes a Streamlit web interface for easy testing.

## ✨ Features

- **Neural TTS Model**: Spark-TTS-0.5B fine-tuned specifically for Khmer language
- **High-Quality Output**: 16kHz audio generation with natural prosody
- **Web Interface**: User-friendly Streamlit app for testing
- **Voice Control**: Support for different voice characteristics from training samples
- **Efficient Training**: LoRA-based fine-tuning with minimal compute requirements

## 🎯 Model Details

- **Base Model**: Spark-TTS-0.5B/LLM
- **Training Method**: LoRA + SFT (Supervised Fine-Tuning)
- **Dataset**: OpenSLR Khmer TTS (2,906 samples)
- **Language**: Khmer (ភាសាខ្មែរ)
- **Sample Rate**: 16kHz
- **Architecture**: BiCodec audio tokenizer + Language model

## 📁 Project Structure

