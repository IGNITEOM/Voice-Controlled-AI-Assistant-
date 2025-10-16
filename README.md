# Voice-Controlled-AI-Assistant-
The Voice-Controlled AI Assistant is a smart Python-based desktop assistant that listens to your voice commands and performs various system and web tasks automatically. It uses speech recognition to understand user input and text-to-speech to respond naturally — making your PC interaction hands-free and efficient.

## Features

  Speech Recognition: Understands voice commands using SpeechRecognition.
  
  Text-to-Speech: Responds in a human-like voice using pyttsx3.
  
  Web Automation: Opens websites (like Google, YouTube, or Gmail) through webbrowser.
  
  System Control: Can open applications, perform searches, and execute tasks on your system.
  
  Modular Design: Easy to extend with custom commands or AI integrations (like ChatGPT APIs).

## How It Works

  The assistant continuously listens for your command via the microphone.
  
  It converts speech to text using the SpeechRecognition library.
  
  Based on the recognized command, it performs the required task — like opening an app, browsing a website, or speaking a response.
  
  The assistant gives feedback using pyttsx3 speech synthesis.

## Technologies Used

  Python 3.10+
  
  SpeechRecognition – For converting voice to text
  
  pyttsx3 – For speech output
  
  Webbrowser – For web navigation
  
  (Optional) Add-ons like os, datetime, and subprocess for system-level operations

## Example Commands

  Open YouTube
  
  Search for AI on Google
  
  What time is it
  
  Open Notepad

## Future Enhancements

  Integrate with OpenAI GPT API for conversational responses
  
  Add GUI interface for better interaction
  
  Enable home automation and system monitoring features
