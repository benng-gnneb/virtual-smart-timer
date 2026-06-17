# Virtual IoT Smart Timer Client

This repository contains the virtual IoT device client wrapper for our team's Smart Timer system. The script captures voice commands via the microphone, communicates with our team's local AI edge server, parses execution parameters, and plays back the corresponding text-to-speech spoken feedback.

## 🛠️ Features
* **Speech-to-Text Integration:** Listens continuously via the microphone.
* **Local NLP Processing:** Forwards text to the team's local Qwen2.5 / Whisper AI server endpoint.
* **Text-to-Speech Output:** Generates dynamic spoken responses (SSML) using Azure Cognitive Services.
* **Robust Mock Mode:** Safe, local testing fallback if cloud/local server endpoints are offline.

## 🚀 Getting Started

### 1. Prerequisites
Install the required Python dependencies:
```bash
pip install -r requirements.txt
