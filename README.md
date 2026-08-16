# Text Summarizer using T5 Transformer

A Transformer-based text summarization application that generates concise summaries from dialogues and textual content using a fine-tuned T5 (Text-to-Text Transfer Transformer) model from Hugging Face.

The project covers the complete NLP workflow — from data preprocessing and tokenization to Transformer fine-tuning, model saving, testing, and deployment through a FastAPI backend with a simple web interface.

---

## Project Overview

Summarizing long conversations manually can be time-consuming. This project aims to automatically understand a dialogue or textual content and generate a short, meaningful summary.

The application accepts conversation/dialogue as input and uses a fine-tuned T5 Transformer model to generate a concise summary.

It can also format the generated information into an email-style summary, making the system useful for summarizing meetings, discussions, conversations, and other textual content.

---

## Features

- Dialogue and text summarization
- Fine-tuned T5 Transformer model
- Hugging Face Transformers integration
- Custom dataset preprocessing
- T5 tokenization
- Model fine-tuning
- Saved trained model and tokenizer
- FastAPI backend
- Simple web-based interface
- Concise content summary generation
- Email-style summary generation
- Model testing and inference

---

## Tech Stack

### Machine Learning / NLP

- Python
- PyTorch
- Hugging Face Transformers
- T5 (Text-to-Text Transfer Transformer)
- Pandas
- NumPy

### Backend

- FastAPI
- Uvicorn

### Frontend

- HTML
- CSS
- JavaScript

### Development

- Jupyter Notebook
- VS Code
- Git
- GitHub

---

## Project Workflow

The overall workflow of the project is:

```text
Dialogue / Text Content
        ↓
Data Preprocessing
        ↓
T5 Tokenization
        ↓
Fine-Tuned T5 Transformer
        ↓
Text Generation
        ↓
Generated Summary
        ↓
Web Interface