# CodeGuru - Local AI Coding Assistant

CodeGuru is a lightweight, local web application that provides an interactive chat interface for an AI coding assistant. Built using **Gradio** for the frontend UI and **Ollama** to run highly optimized models locally, CodeGuru helps you write, debug, and optimize code right from your machine without needing cloud APIs.

## 🚀 Features
* **100% Local Processing:** Your code and prompts stay entirely private on your local machine.
* **Gradio Web Interface:** A clean, easy-to-use UI featuring a simple input prompt and response viewer.
* **Optimized for Hardware:** Designed to run efficiently on standard consumer hardware using lightweight base models.

---

## 🛠️ Prerequisites

Before setting up the project, ensure you have the following installed:
* [Python 3.10+](https://www.python.org/downloads/)
* [Ollama](https://ollama.com/)

---

## 📦 Setup Instructions

### 1. Configure the Local LLM Backend
Open your terminal or PowerShell and run the following commands to download a lightweight base model and build your custom `codeguru` assistant:

```bash
# Pull the optimized coding model
ollama run qwen2.5-coder:1.5b

# Create the custom CodeGuru agent using your Modelfile
ollama create codeguru -f modelfile

pip install -r requirements.txt requests
python app.py


## 📁 Project Structure
```text
Codellama (2)/
│
├── .gradio/                 # Gradio internal cache and flag data
├── app.py                   # Main Python script handling interface and API requests
├── modelfile                # Ollama configuration file (system prompt, temperature)
└── requirements.txt         # Python package dependencies (LangChain, Gradio)
Here is a preview of the application interface running locally:
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bd21945e-39b2-4bdf-b615-92e7ffef146b" />


