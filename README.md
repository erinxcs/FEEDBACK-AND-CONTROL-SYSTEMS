# Feedback and Control Systems

Laboratory activities, midterm exam solutions, hardware serial control sketches, AI/RAG explorations, and the **Coach AI-rinx** final project for **Feedback and Control Systems** (Computer Engineering).

## Overview

This repository combines classical linear control systems modeling in Python (`python-control`, `SymPy`, `Matplotlib`), Arduino serial actuation via `pyserial`, local LLM and LangChain/FAISS agentic RAG notebooks, and a voice-enabled Telegram coaching workflow built with n8n and Faster-Whisper.

## Repository Structure

### Control Systems Modeling & Analysis

| Path | Description |
| --- | --- |
| [`act2.ipynb`](act2.ipynb) | Transfer function creation (`G(s) = (10s + 20) / (s^3 + 15s^2 + 50s)`) and unit step response plot |
| [`act3.ipynb`](act3.ipynb) | Pole and zero calculation, pole-zero map (`pzmap`), and step response visualization |
| [`act4_1.ipynb`](act4_1.ipynb) | Underdamped second-order system (`G(s) = 1 / (s^2 + 2s + 2)`): poles, pole-zero map, and step response |
| [`act4_2.ipynb`](act4_2.ipynb) | Critically damped second-order system (`G(s) = 1 / (s^2 + 2s + 1)`): poles, pole-zero map, and step response |
| [`act9.ipynb`](act9.ipynb) | Interactive symbolic differential-equation solver (`SymPy` + `python-control`) generating Laplace equations, `G(s) = Y(s)/X(s)`, pole-zero maps, Bode plots, step responses, and impulse responses |
| [`Midterm Exam/`](Midterm%20Exam/) | Three higher-order transfer function analysis notebooks (`prob1.ipynb`, `PROB2.ipynb`, `prob3.ipynb`) with pole-zero maps and step responses |

### Hardware & Serial Control (Arduino + PySerial)

| Path | Description |
| --- | --- |
| [`act6/`](act6/) | Arduino LED serial controller (`activity 6.ino`, pin 13, 9600 baud) paired with a Python `pyserial` interactive notebook (`mainSerial.ipynb`) |
| [`act7/`](act7/) | Arduino servo angle controller (`servoactivity.ino`, pin 9, `0-180` degrees) paired with a Python `pyserial` control notebook (`servoavtivity.ipynb`) |

### Local LLM & Agentic RAG Experiments

| Path | Description |
| --- | --- |
| [`Act10/`](Act10/) | Local LM Studio OpenAI-compatible streaming chat (`main.ipynb`), transfer function + LangChain/FAISS RAG with Word document export (`main (1).ipynb`), and Gemini model check (`GeminiPro_UB_Acc_test.ipynb`) |
| [`Act11/`](Act11/) | Multi-tool LangChain Agentic RAG (`main.ipynb`) over `short_story.pdf` with a saved `faiss_index/`, local LM Studio endpoint, calculator, Wikipedia extractor, `.docx` creator, and `requirements.txt` |

### Final Project - Coach AI-rinx (`Final project/`)

| File | Description |
| --- | --- |
| [`Final project/Coach AI-rinx-final.json`](Final%20project/Coach%20AI-rinx-final.json) | 38-node n8n workflow (`Coach AI-rinx-V2-Voice`) integrating Telegram triggers/replies, Google Sheets logging, HTTP requests, and voice transcription |
| [`Final project/server.py`](Final%20project/server.py) | Flask HTTP server (`POST /transcribe` on port `5000`) using `faster-whisper` (`base` model) to transcribe uploaded `.ogg` audio |
| [`Final project/transcribe.py`](Final%20project/transcribe.py) | Command-line script for transcribing an audio file with `faster-whisper` |
| [`Final project/Bonaobra,CJE_FinalProject-documentation.pdf`](Final%20project/Bonaobra,CJE_FinalProject-documentation.pdf) | Final project documentation |

## Tech Stack

- **Control & Scientific Python:** Jupyter Notebook, `control` (`python-control`), `sympy`, `numpy`, `matplotlib`
- **Hardware Interfacing:** Arduino C/C++ (`Servo.h`, Serial), `pyserial`
- **AI / RAG & Voice Automation:** `langchain`, `faiss-cpu`, `sentence-transformers`, `pypdf`, `python-docx`, `wikipedia`, `openai` (LM Studio), `google-generativeai`, `flask`, `faster-whisper`, n8n

## Getting Started

1. **Control Systems & Serial Notebooks:**
   ```powershell
   pip install control sympy numpy matplotlib pyserial
   ```
   Update the serial port (`COM6` by default in `act6/` and `act7/`) to match your connected Arduino board before running hardware notebooks.

2. **Agentic RAG (`Act11/`):**
   ```powershell
   pip install -r Act11/requirements.txt
   ```
   Start your local OpenAI-compatible LLM server (e.g., LM Studio) and verify the configured `base_url` and model name before executing cells.

3. **Coach AI-rinx Transcription Server (`Final project/`):**
   ```powershell
   pip install flask faster-whisper
   python "Final project/server.py"
   ```
   Import `Final project/Coach AI-rinx-final.json` into n8n and configure your Telegram and Google Sheets credentials.

> **Note:** Replace any placeholder or course-era credentials and keep personal API keys in environment variables rather than committing them to notebooks.

## Author

Carl Jayson Eli B. Bonaobra - Computer Engineering (CPE3A)
