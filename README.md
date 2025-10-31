SentioAI — Sentiment and Emotion Analyzer
Overview

SentioAI is an advanced AI-powered sentiment and emotion analyzer capable of understanding the tone and emotions behind both text and voice inputs.
The project combines Natural Language Processing (NLP) and Speech Recognition techniques to detect whether the input expresses happiness, sadness, anger, neutrality, or other sentiments.

This tool is designed for research, academic learning, and developers exploring emotion-aware systems.

Features

Text Sentiment Analysis: Detects the sentiment of written text (Positive, Negative, Neutral).

Voice Emotion Detection: Captures audio input, converts it into text, and analyzes its emotional tone.

Gradio Interface: A clean, interactive web-based interface to test the model directly.

Pretrained Model Integration: Utilizes transformer-based NLP models for robust emotion detection.

Tech Stack

Language: Python

Libraries:

transformers (for text classification)

torch (for deep learning)

speech_recognition (for converting voice to text)

gradio (for interface)

scikit-learn, matplotlib, seaborn (for evaluation and visualization)

How It Works

Text Input:

User enters a sentence into the text box.

Model predicts the sentiment class and displays it instantly.

Voice Input:

User records their voice through the microphone.

The audio is transcribed into text using SpeechRecognition.

The text is passed to the model for emotion detection.

Output:

Displays the predicted sentiment and emotion intensity.

Installation

Clone this repository:

git clone https://github.com/yourusername/SentioAI.git
cd SentioAI


Install required dependencies:

pip install -r requirements.txt


If you don't have a requirements.txt, create one:

transformers
torch
gradio
speechrecognition
scikit-learn
matplotlib
seaborn

Usage

Run the Gradio interface:

python app.py


After execution, a local web URL will be displayed (for example http://127.0.0.1:7860).
Open it in your browser to interact with SentioAI.
