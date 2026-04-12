# Audio Recognition System using Speech Recognition

> **Automatic Speech-to-Text Transcription from Audio Files using Google Speech Recognition**

[![Python](https://img.shields.io/badge/Python-3.x-yellow?logo=python&logoColor=white)]()
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)]()
[![Colab](https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![SpeechRecognition](https://img.shields.io/badge/Library-SpeechRecognition%203.14.3-blue)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)]()

---

## 📄 Overview

This project is a Python-based **audio transcription system** built inside a Jupyter Notebook. It accepts any audio file as input, converts it to the required WAV format using **ffmpeg**, and then transcribes the spoken content to text using **Google's Speech Recognition API** via the `SpeechRecognition` library.

Rather than returning a single deterministic result, the pipeline handles errors gracefully — distinguishing between unrecognizable audio and network/service failures.

---

## ⚙️ How It Works

```
User provides audio file path
        ↓
ffmpeg converts file → converted_audio.wav
(16-bit PCM, 16 kHz sample rate)
        ↓
SpeechRecognition loads WAV file
        ↓
Audio data sent to Google Speech Recognition API
        ↓
Transcribed text printed as output
```

---

## ✨ Features

- **Multi-format support** — Accepts any audio format (MP3, MP4, WAV, OGG, etc.) and converts to WAV via ffmpeg before processing
- **Google Speech Recognition** — Leverages Google's cloud-based engine for accurate, language-aware transcription
- **Graceful error handling** — Handles unrecognizable audio (`UnknownValueError`) and API failures (`RequestError`) with informative messages
- **Colab-ready** — Designed to run directly in Google Colab with inline installation of all dependencies
- **Minimal setup** — Only two notebook cells: one for installation, one for the full pipeline

---

## 🛠️ Tech Stack

| Tool / Library | Version | Purpose |
|---|---|---|
| Python | 3.x | Core language |
| `SpeechRecognition` | 3.14.3 | Speech-to-text via Google API |
| `pydub` | 0.25.1 | Audio file handling |
| `ffmpeg-python` | 0.2.0 | Python bindings for ffmpeg |
| `ffmpeg` | 4.4.2 | Audio format conversion |
| `scipy` | — | WAV file I/O |
| Google Colab | — | Runtime environment (T4 GPU) |

---

## 🚀 Getting Started

### Option 1 — Run on Google Colab (Recommended)

1. Open `code.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Run **Cell 1** to install all dependencies
3. Run **Cell 2**, enter your audio file path when prompted, and get the transcription

### Option 2 — Run Locally

**Prerequisites:**

```bash
pip install SpeechRecognition pydub ffmpeg-python
```

```bash
# Linux / WSL
sudo apt-get update && sudo apt-get install ffmpeg

# macOS (Homebrew)
brew install ffmpeg

# Windows — download from https://ffmpeg.org/download.html
```

**Clone and run:**

```bash
git clone https://github.com/<your-username>/Audio_Recognition_system_using_Speech_Recognition.git
cd Audio_Recognition_system_using_Speech_Recognition
jupyter notebook code.ipynb
```

---

## 💻 Code Overview

```python
import speech_recognition as sr
import ffmpeg

recognizer = sr.Recognizer()

def speech_to_text(audio_file):
    # Step 1: Convert input to 16-bit PCM WAV at 16 kHz
    wav_audio_path = "converted_audio.wav"
    ffmpeg.input(audio_file).output(
        wav_audio_path, format='wav', acodec='pcm_s16le', ar='16000'
    ).run(overwrite_output=True, capture_stderr=True, capture_stdout=True)

    # Step 2: Load WAV and transcribe via Google Speech Recognition
    with sr.AudioFile(wav_audio_path) as source:
        audio_data = recognizer.record(source)

    return recognizer.recognize_google(audio_data)

audio_file = input("Paste your audio path here-> ")
print(f"Final Transcription (Audio): {speech_to_text(audio_file)}")
```

---

## 🧪 Example

**Input:**
```
Paste your audio path here-> /content/VID_20250901_184658.wav
```

**Output:**
```
Final Transcription (Audio): hello this is for the project that I'm making
and it's quite difficult to find a man talking to himself with audio also
```

---

## ⚠️ Error Handling

| Scenario | Output |
|---|---|
| Audio too noisy / unclear | `"Speech Recognition could not understand audio"` |
| No internet / API failure | `"Could not request results from Google Speech Recognition service; <error>"` |
| Invalid / corrupt file | `"Error converting audio file with ffmpeg: <stderr>"` |

---

## 📁 Repository Structure

```
📦 Audio_Recognition_system_using_Speech_Recognition
├── 📓 code.ipynb      # Main notebook — installation + transcription pipeline
└── 📄 README.md
```

---

## 🔮 Possible Improvements

- Add support for **long audio files** using chunked transcription
- Integrate **OpenAI Whisper** as an offline, API-free alternative
- Add a **language selection** parameter to support non-English audio
- Build a simple **Gradio / Streamlit UI** for drag-and-drop audio upload
- Export transcriptions to a `.txt` or `.srt` subtitle file

---

## 📚 References

- [SpeechRecognition Library Docs](https://pypi.org/project/SpeechRecognition/)
- [ffmpeg Documentation](https://ffmpeg.org/documentation.html)
- [Google Cloud Speech-to-Text](https://cloud.google.com/speech-to-text)
- [pydub Documentation](https://github.com/jiaaro/pydub)

---

*This project was developed and tested on Google Colab (Python 3.12, Ubuntu 22.04, T4 GPU runtime).*
