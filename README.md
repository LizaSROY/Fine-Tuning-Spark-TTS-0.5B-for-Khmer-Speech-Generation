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

```
.
├── Spark_TTS_Models/
│   └── spark_tts_khmer_0.5b/        # Trained model (LoRA adapter)
├── Spark-TTS/                        # Spark-TTS library
├── khmer_sparktts_transliteration/   # Processed dataset
├── app.py                            # Streamlit web app
├── Spark_TTS_Khmer_Local_(1).ipynb  # Training notebook
└── README.md
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- CUDA-capable GPU (recommended for training)
- 8GB+ RAM

### Installation

1. **Clone the repository**
```bash
git clone <[(https://github.com/LizaSROY/Fine-Tuning-Spark-TTS-0.5B-for-Khmer-Speech-Generation)>
cd <Fine-Tuning-Spark-TTS-0.5B-for-Khmer-Speech-Generation)>
```

2. **Install dependencies**
```bash
pip install streamlit transformers datasets soundfile torch torchaudio
```

3. **Download required files**
   - Trained model: Place in `Spark_TTS_Models/spark_tts_khmer_0.5b/`
   - Dataset: Place in `khmer_sparktts_transliteration/`
   - Spark-TTS: Clone from Spark-TTS repository

### Running the App

**Local Deployment:**
```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`

**Google Colab Deployment:**
1. Upload the notebook to Google Colab
2. Mount Google Drive
3. Run all cells
4. Access via public Cloudflare URL

## 💻 Usage

### Web Interface

1. Open the Streamlit app
2. Enter Khmer text in the input box
3. Click "Generate Speech"
4. Listen to or download the generated audio

**Example inputs:**
- សួស្តី (Hello)
- អរគុណ (Thank you)
- ជំរាបសួរ (Greetings)
- លាហើយ (Goodbye)

### Python API

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from sparktts.models.audio_tokenizer import BiCodecTokenizer
import soundfile as sf

# Load model
model = AutoModelForCausalLM.from_pretrained("Spark_TTS_Models/spark_tts_khmer_0.5b")
tokenizer = AutoTokenizer.from_pretrained("Spark_TTS_Models/spark_tts_khmer_0.5b")
audio_tokenizer = BiCodecTokenizer("Spark-TTS-0.5B", "cpu")

# Generate speech
text = "សួស្តី"
# ... (see notebook for complete code)
```

## 🎓 Training

The model was trained using:

- **Framework**: Unsloth + Transformers + TRL
- **Training Data**: 2,615 samples (90% split)
- **Validation Data**: 291 samples (10% split)
- **Epochs**: 5
- **Batch Size**: 1 (effective 8 with gradient accumulation)
- **Learning Rate**: 1e-4
- **Optimizer**: AdamW 8-bit
- **Training Time**: ~2-3 hours on T4 GPU

**Training notebook:** `Spark_TTS_Khmer_Local_(1).ipynb`

## 📊 Dataset

**OpenSLR Khmer TTS Dataset**
- Source: [Hugging Face](https://huggingface.co/datasets/djsamseng/openslr-khmer-tts-asr)
- Total Samples: 2,906 audio-text pairs
- Language: Khmer
- Format: Audio (48kHz) + Khmer text + Transliteration

## 🛠️ Technical Details

### Model Architecture

1. **Text Encoding**: Tokenize Khmer text into input IDs
2. **Language Model**: Generate semantic audio tokens
3. **Voice Encoding**: 32 global tokens for voice characteristics
4. **Audio Decoding**: BiCodec converts tokens to waveform

### Inference Pipeline

```
Khmer Text → Tokenizer → LLM → Semantic Tokens → BiCodec → Audio Waveform
                                      ↑
                              Global Voice Tokens
```

## 📝 Model Outputs

- **Format**: WAV audio file
- **Sample Rate**: 16kHz
- **Channels**: Mono
- **Duration**: Variable (based on text length)

## 🐛 Troubleshooting

**Issue: "No module named 'unsloth'"**
```bash
# Option 1: Install unsloth
pip install unsloth

# Option 2: Use transformers directly (see app.py alternative version)
```

**Issue: "Model not found"**
- Ensure model path is correct: `Spark_TTS_Models/spark_tts_khmer_0.5b/`
- Check that all model files are present (adapter_model.safetensors, tokenizer files, etc.)

**Issue: "CUDA out of memory"**
- Use CPU inference: Set `device="cpu"`
- Reduce `max_new_tokens` to 1024 or lower
- Use smaller batch size

## 📈 Performance

- **Inference Speed**: ~2-5 seconds per sentence (GPU)
- **Model Size**: ~877 MB (LoRA adapter)
- **Quality**: Natural-sounding Khmer speech with good prosody

## 🔮 Future Improvements

- [ ] Support for longer text inputs
- [ ] Multiple voice options
- [ ] Emotion control
- [ ] Speed/pitch adjustment
- [ ] Real-time streaming
- [ ] Mobile app deployment

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project uses:
- **Spark-TTS**: [Check original repository for license]
- **OpenSLR Dataset**: CC BY-SA 4.0
- **Model**: [Specify your license]

## Acknowledgments

- **Spark-TTS Team**: For the base TTS model
- **OpenSLR**: For the Khmer TTS dataset
- **Unsloth**: For efficient fine-tuning framework
- **Hugging Face**: For model hosting and tools


## References

- [Spark-TTS Repository](https://github.com/AI4Bharat/IndicTTS/tree/master/Spark-TTS)
- [OpenSLR Khmer Dataset](https://huggingface.co/datasets/djsamseng/openslr-khmer-tts-asr)
- [Unsloth Documentation](https://github.com/unslothai/unsloth)

---

**Note**: This model is intended for research and educational purposes. Please ensure appropriate use of generated speech content.
