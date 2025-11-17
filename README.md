# 🎙️ EchoSense AI

### *Real-Time Voice Intelligence: Transcription + Summarization + Emotions + Action Items*

EchoSense AI is an intelligent **speech-to-insight platform** that converts speech into structured actionable text with advanced AI:

✔ Whisper ASR for accurate voice-to-text
✔ BART summarization for concise meaning
✔ Emotion classification using Transformer models
✔ Action item extraction (tasks, deadlines, etc.)
✔ Key point highlighting for instant understanding

A perfect AI assistant for:
🧑‍💼 Meetings | 📚 Lectures | 🎙 Interviews | 📝 Brainstorming | 📱 Voice notes

---

## ✨ Features

| Feature               | AI Model                    |
| --------------------- | --------------------------- |
| Voice → Text          | OpenAI Whisper              |
| Automatic Summary     | Facebook BART-large-CNN     |
| Emotion Detection     | DistilRoBERTa Emotion Model |
| Key Points Extraction | NLTK Sentence Splitting     |
| Action Items          | Rule-based NLP task mining  |
| Web UI                | Streamlit                   |

---

## 🧠 Architecture

```
User Voice → Whisper ASR → Text Processing →
 Summarization → Emotion Detection →
 Insights Dashboard (Streamlit UI)
```

---

## 🔧 Tech Stack

* Python 3.x
* Streamlit
* OpenAI Whisper
* Hugging Face Transformers
* PyTorch
* NLTK NLP Toolkit

---

## 📦 Installation & Run

### Clone Repo

```bash
git clone https://github.com/<your-username>/echosense-ai.git
cd echosense-ai
```

### Install Requirements

```bash
pip install -r requirements.txt
```

### Run App

```bash
streamlit run app.py
```

---

## 🧩 How It Works (Inside the App)

| Step                        | Description                                       |
| --------------------------- | ------------------------------------------------- |
| 1️⃣ Record your voice       | The app captures WAV audio                        |
| 2️⃣ ASR Converts to Text    | Whisper transcribes                               |
| 3️⃣ AI Summarizes Text      | BART generates summary                            |
| 4️⃣ Emotional Tone Analysis | Emotion classifier returns “Happy”, “Angry”, etc. |
| 5️⃣ Key Points Extracted    | Top sentences extracted                           |
| 6️⃣ Action Items Mined      | Finds tasks & commitments                         |

---

## 📍 Real-World Applications

* Meeting Minutes Automation
* YouTube Podcast / Lecture Summaries
* Therapy Session Analysis
* CRM Call Insights
* Student Voice Notes → Study Summaries
* Accessibility for Hearing-Impaired Users

---

## 🚀 Future Enhancements

| Feature                     |   Status   |
| --------------------------- | :--------: |
| Speaker diarization         | 🕒 Planned |
| Multilingual emotions       | 🕒 Planned |
| Full text topic extraction  |     🔜     |
| Export summary as PDF/Email |     🔜     |

---

## 👨‍💻 Developer

**Sahil Kochar**
MCA in AIML — Jain (Deemed-to-be) University
📍 Bengaluru, India
🔗 Portfolio: *(Add when available)*

---

## 🛡 License

MIT License — Free for academic + personal use

---

⭐ If you like this project, **Star the Repository**!

> “Your voice holds insights. EchoSense reveals them.”
