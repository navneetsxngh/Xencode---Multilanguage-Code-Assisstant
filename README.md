# 🤖 Xencode — Multilanguage Code Assistant

> A local AI-powered coding assistant built with CodeLlama, Ollama, and Gradio. Ask coding questions, debug errors, and learn programming concepts across multiple languages — all running privately on your machine.

---

## 📸 Preview

> Xencode runs as a clean web UI in your browser via Gradio — no internet required after setup.

---

## ✨ Features

- 💬 **Conversational memory** — remembers previous prompts in the session for context-aware responses
- 🌐 **Multilanguage support** — Python, JavaScript, Java, C++, C#, Go, Rust, TypeScript, and more
- 🐛 **Debugging help** — identifies root causes and explains fixes clearly
- 📚 **Teaching mode** — breaks down complex concepts with examples and analogies
- 🔒 **100% local** — no data sent to any external server, fully private
- ⚡ **Simple web UI** — powered by Gradio, accessible from any browser

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Ollama](https://ollama.com) | Local LLM runtime |
| [CodeLlama](https://ollama.com/library/codellama) | Base model for code understanding |
| [Gradio](https://gradio.app) | Web UI framework |
| Python | Backend / API logic |

---

## 📦 Installation & Setup

### Prerequisites

- Python 3.8+
- [Ollama](https://ollama.com/download) installed and running

---

### 1. Clone the repository

```bash
git clone https://github.com/navneetsxngh/Xencode---Multilanguage-Code-Assisstant.git
cd Xencode---Multilanguage-Code-Assisstant
```

### 2. Create and activate a virtual environment

```bash
python -m venv Genv

# Windows
Genv\Scripts\activate

# macOS / Linux
source Genv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create the Xencode model with Ollama

```bash
ollama create Xencode -f modelfile
```

### 5. Run the app

```bash
python app.py
```

Then open your browser and go to: **http://127.0.0.1:7860**

---

## 🗂️ Project Structure

```
Xencode---Multilanguage-Code-Assisstant/
│
├── app.py              # Main application — Gradio UI + Ollama API logic
├── modelfile           # Custom Ollama modelfile for Xencode
├── requirements.txt    # Python dependencies
└── .gitignore
```

---

## 💡 Usage

1. Type your coding question or paste your code in the text box
2. Hit **Submit**
3. Xencode will respond with explanations, fixes, or examples

**Example prompts:**
- *"Explain how recursion works in Python with an example"*
- *"Debug this JavaScript code: ..."*
- *"What is the difference between a list and a tuple?"*
- *"Write a binary search function in C++"*

---

## ⚙️ Configuration

You can tweak the model's behaviour by editing the `modelfile`:

```
PARAMETER temperature 0.7   # Lower = more precise, Higher = more creative
```

---

## 📋 Requirements

```
gradio
requests
```

---

## 👤 Author

**Navneet Singh**
- GitHub: [@navneetsxngh](https://github.com/navneetsxngh)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> ⭐ If you found this useful, consider giving the repo a star!