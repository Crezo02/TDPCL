# Muranti: Rural Telugu ↔ English NLP Translator 🌾

Muranti is an advanced AI-powered Voice-to-Voice translation pipeline designed to bridge the linguistic gap between rural Telugu dialects and standard English. 

Unlike traditional translators that rely on standard, formal Telugu ("News Telugu"), Muranti is specifically conceptualized to handle the unique phonetics, colloquialisms, and slang found in rural regions (e.g., Rayalaseema, Telangana, Coastal dialects).

---

## 🚀 The AI Pipeline Architecture

A bidirectional Voice-to-Voice translation system requires a cascaded NLP pipeline. The architecture of Muranti consists of three primary machine learning components:

### 1. Automatic Speech Recognition (ASR) - Speech-to-Text
*   **Role:** Captures the rural Telugu or English audio and converts it into text.
*   **Implementation:** Currently utilizing the browser's native **Web Speech API** for real-time, low-latency voice transcription directly in the browser.
*   **Future Scope:** Fine-tuning foundational models like **IndicWav2Vec** or **OpenAI Whisper** on a custom dataset of rural Telugu voice recordings to handle heavy local accents.

### 2. Machine Translation (MT) - Text-to-Text (The NLP Core)
*   **Role:** Translates the Telugu text into English (or vice versa).
*   **Implementation:** The application currently runs real NLP translations using the **MyMemory Translation API** for immediate, high-quality bidirectional translation.
*   **Local AI Support:** The codebase is also pre-configured with **Transformers.js**, enabling the ability to download and run Hugging Face models (like `Xenova/opus-mt-te-en`) entirely offline inside the browser.
*   **The MuRIL Strategy (Future):** MuRIL (Multilingual Representations for Indian Languages) by Google is an **Encoder-only** model. To use it for translation, an **Encoder-Decoder Architecture** must be built, using MuRIL as the encoder and a custom transformer as the decoder.

### 3. Text-to-Speech (TTS) - Text-to-Voice
*   **Role:** Converts the translated English or Telugu text back into spoken audio.
*   **Implementation:** Powered by the **Web Speech Synthesis API**, dynamically detecting the target language and synthesizing human-like audio feedback.

---

## 💻 The Web Interface (Functional Prototype)

To demonstrate the pipeline flow and provide a tangible interface for stakeholders, a premium, fully-functional Frontend Web Application has been developed. 

### Features of the Application
*   **Real-time Voice Recording:** Click the microphone button to actually record your voice and watch it transcribe in real-time.
*   **Live Translation:** See the translation pipeline activate visually as the NLP models process the text and return translations with Confidence Scores.
*   **Bi-Directional Support:** Easily swap between `Telugu → English` and `English → Telugu`.
*   **Interactive Phrasebook:** A built-in database of 100+ rural household sentences categorized into 10 groups (Farming, Kitchen, Health, etc.). Clicking any phrase automatically pushes it through the NLP translation pipeline.
*   **Zero-Dependency Setup:** The current prototype runs entirely in the browser using HTML, Vanilla CSS, and JavaScript. No backend servers or Node.js installations are required!

### How to Run the App
1. Navigate to the project directory.
2. Double-click the `index.html` file to open it in your preferred web browser (Chrome or Edge recommended for best Speech API support).
3. Allow Microphone permissions when prompted.
4. Speak, type, or click a phrasebook card to see the NLP translation in action!

---

## 🛠️ Next Steps for Full Implementation

1. **Data Collection:** Gather parallel datasets mapping rural Telugu audio and transcripts to English.
2. **Model Training:** 
   * Fine-tune the ASR model on the rural audio dataset.
   * Train the Decoder component alongside the MuRIL encoder on parallel text corpora.
3. **Backend Integration:** Implement a Python backend (using FastAPI or PyTorch) to serve the heavy custom models if they exceed browser limits.
