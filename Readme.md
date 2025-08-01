# 🧠 Prompt Engineering with Gemini API on Vertex AI

This repository documents my hands-on work from Google Cloud’s "Prompt Engineering with Gemini API" lab. The lab explores how to design effective prompts for Large Language Models (LLMs) using Google’s Gemini models (Pro and Flash) on Vertex AI.

## 📌 Overview

Prompt engineering is a critical skill when working with LLMs to ensure accurate, safe, and consistent outputs. This lab taught and implemented best practices for:

- Designing concise and well-defined prompts
- Guardrailing output using system instructions
- Using examples (few-shot learning) to improve response quality
- Reducing hallucinations and output variability
- Converting generative tasks to classification tasks for safety

## 🚀 Tools & Technologies Used

- 🧠 **Gemini Pro** & **Gemini Flash** (LLMs by Google DeepMind)
- ☁️ **Vertex AI Workbench** (Google Cloud)
- 🐍 **Python 3 (Jupyter Notebooks)**
- 📦 Google GenAI SDK (`google.generativeai`)
- ✨ Prompt Engineering Concepts (few-shot, zero-shot, system prompts, task decomposition)

## 🎯 Use Cases Covered

- ✍️ Ideation & Content Generation
- ❓ Question Answering
- ✅ Text Classification
- 🧵 Text Extraction
- 📄 Text Summarization
- 🧭 System Instructions for Output Guardrails

## 📁 Repository Structure

Prompt-Engineering-with-Gemini-API-Google-Cloud/
├── intro_prompt_design-v2.0.0.ipynb # Main notebook used in Vertex AI Workbench
└── README.md # You're here!


## 📷 Sample Prompt Techniques

**Prompt with example and system instruction:**
```python
prompt = """
You are a helpful and concise AI assistant. Only answer travel-related questions.

Q: What are the best places to visit in Japan?
A: Tokyo, Kyoto, and Osaka are top destinations for culture, history, and modern attractions.

Q: What's 2 + 2?
A: [Irrelevant Question]
"""
🧠 Key Takeaways
Be concise and task-specific in prompts

Avoid combining multiple tasks in a single prompt

Include representative examples to guide the model

Use system prompts to reduce hallucinations

Convert generative questions into classification format for safety

📚 References
Gemini API Documentation

Google GenAI SDK

Prompt Engineering Guide

🏆 Certificate
Completed on Google Cloud Skills Boost (1 August 2025)
