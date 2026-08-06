# 🤖 Build Your Own LLM App (For Kids)

Welcome! This simple project lets you connect a **Python Backend** (`core.py`) to an **Interactive Web UI** (`index.html`) powered by Google's Gemini LLM.

---

## 🚀 Quick Start (3 Steps)

### Step 1: Install Requirements
Open your terminal / command prompt and run:
```bash
pip install flask google-genai
```

### Step 2: Set your API Key in `core.py`
Open `core.py` and set your Gemini API key:
```python
API_KEY = "YOUR_GEMINI_API_KEY"
```

### Step 3: Run your AI App!
Run the python script:
```bash
python core.py
```

Then open your browser and go to:
👉 **[http://localhost:5000](http://localhost:5000)**

---

## 🧠 How it Works

1. **`templates/index.html`**: The web interface where you type prompts and see AI answers.
2. **`core.py`**: The Python backend that receives your prompt, sends it to the Gemini LLM API, and returns the response.
