# AI-Powered Personalized Engagement Companion

## Overview

AI-Powered Personalized Engagement Companion is an intelligent assistant designed to improve user engagement, productivity, and well-being through personalized interactions. The application analyzes user conversations and behavioral patterns to identify emotional states such as stress, boredom, and low motivation, and provides tailored recommendations, reminders, and note-taking assistance.

The system operates with a privacy-focused architecture by utilizing a locally hosted Large Language Model (LLM) through Ollama, enabling fast and secure AI interactions without requiring continuous internet connectivity.

---

## Features

* Emotion and mood detection using Natural Language Processing (NLP)
* Personalized recommendations based on user preferences and emotional state
* Smart reminders and task management
* Digital note-taking and organization
* Context-aware conversational AI assistant
* Offline AI interaction using Ollama
* Secure local data storage with SQLite
* Cross-platform mobile interface built with Flutter

---

## Technology Stack

### Backend

* Python
* FastAPI
* SQLite
* Ollama (Local LLM)

### Frontend

* Flutter
* Dart

### AI & NLP

* Natural Language Processing (NLP)
* Sentiment and Emotion Analysis
* Context Management

---

## Project Architecture

```text
AI-Powered-Personalized-Engagement-Companion
│
├── companion_backend
│   ├── app
│   ├── services
│   ├── models
│   └── api
│
├── companion_flutter
│   ├── lib
│   ├── screens
│   ├── widgets
│   └── services
│
├── README.md
└── requirements.txt
```

## Key Functionalities

### Emotional Awareness

The system analyzes user messages to understand emotional patterns and engagement levels.

### Personalized Recommendations

Provides customized suggestions and motivational support based on user preferences and interaction history.

### Notes and Memory Management

Allows users to create, store, and organize important notes and information.

### Reminder System

Schedules reminders and notifications to improve productivity and task completion.

### Privacy-Focused AI

Runs AI models locally using Ollama to ensure user data remains under user control.


