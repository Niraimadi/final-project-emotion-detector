# Emotion Detection Web Application

A Python-based web application that analyses text and
identifies underlying emotions using IBM Watson's
Emotion Detection NLP service.

Built using Python, Flask, and IBM Watson NLP capabilities.

## Overview

Understanding the emotional context of text can be useful
in applications such as customer feedback analysis,
conversational systems, and sentiment-related workflows.

This application accepts user-provided text, sends it
for emotion analysis, and presents the identified
emotions along with the dominant emotion.

## Key Features

- Text Analysis: Accept user input for emotion detection.
- AI Integration: Integrate IBM Watson's emotion
  detection service through its REST API.
- Emotion Classification: Identify five emotions:
  anger, disgust, fear, joy, and sadness.
- Dominant Emotion: Identify the emotion with the
  highest prediction score.
- Web Interface: Provide an interactive interface
  using Flask and HTML.
- Input Validation: Handle invalid or empty text input.
- Unit Testing: Validate emotion detection behaviour
  using Python unittest.

## Architecture

User Input
    |
    v
Flask Web Application
    |
    v
Emotion Detection API
    |
    v
IBM Watson NLP Service
    |
    v
Emotion Prediction Scores
    |
    v
Dominant Emotion
    |
    v
Display Results

## Technology Stack

- Language: Python
- Web Framework: Flask
- AI Service: IBM Watson NLP Emotion Detection
- API Integration: Python Requests
- Frontend: HTML, JavaScript
- Testing: Python unittest

## Getting Started

### Prerequisites

- Python
- pip

### Installation

Clone the repository:

    git clone https://github.com/Niraimadi/final-project-emotion-detector.git

    cd final-project-emotion-detector

Install dependencies:

    pip install -r requirements.txt

### Run the Application

    python server.py

Open the application in your browser:

    http://localhost:5000

## Testing

Run the unit tests:

    python -m unittest discover

## Learning Outcomes

This project provided hands-on experience with:

- Integrating external AI services through REST APIs.
- Building Python-based web applications.
- Processing NLP model predictions.
- Implementing input validation and error handling.
- Writing unit tests for AI-integrated applications.
