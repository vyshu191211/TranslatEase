# 🌐 AI Translator App

A modern, multilingual **AI-powered translator** built using **Streamlit**, **LangChain**, and **Groq’s lightning-fast API**. This app provides **real-time, streaming translations** with a sleek, responsive UI.

---

## 📝 About the Project

The **AI Translator App** is a lightweight, efficient web application designed for seamless text translation across multiple languages. Powered by advanced LLM orchestration with **LangChain** and the **Groq API**, this app delivers real-time translated output, character by character, for an interactive experience.

---

## 🚀 Features

- 🌍 **Multilingual Support**: Translate text into English, Spanish, French, Japanese, Telugu, Hindi, Marathi, and more.
- ⚡ **Groq API Integration**: Experience blazing-fast, low-latency translation using Groq’s inference engine.
- 🧠 **LangChain-Powered**: Structured prompt templates ensure accurate communication with LLMs.
- 💬 **Live Streaming Output**: See translations appear character-by-character in real-time.
- 🔐 **Secure API Management**: `python-dotenv` ensures your API keys stay safe and private.

---

## ⚙️ Getting Started

### ✅ Prerequisites

- Python 3.8 or higher
- A **Groq API Key** (and optionally an **OpenAI API Key** if switching models)

---

### 📦 Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/AI-Translator-App.git
cd AI-Translator-App
```

2. **Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

3. **Install the dependencies**

```bash
pip install -r requirements.txt
```

---

### 🔐 Setup API Keys

1. Create a `.env` file in the root directory of the project.

2. Add your API keys to `.env`:

```env
GROQ_API_KEY="gsk_your_groq_api_key_here"
# Optional: For OpenAI usage
OPENAI_API_KEY="sk_your_openai_api_key_here"
```

> ⚠️ **Important:** Never commit your `.env` file to version control. Make sure `.env` is listed in `.gitignore`.

---

### ▶️ Running the App

Activate your virtual environment and run:

```bash
streamlit run app.py
```

Your default web browser will open the app automatically.

---

## 🧑‍💻 Usage

1. Select your **target language** from the dropdown.
2. Paste your **input text** into the text box.
3. Click **Translate**.
4. The translated text will stream live to your screen.

---

## 📂 Project Structure

```
AI-Translator-App/
├── app.py              # Main Streamlit app
├── requirements.txt    # Project dependencies
├── .env                # API keys (excluded from version control)
└── README.md           # Project documentation
```

---

## 📄 Dependencies

- `streamlit`
- `langchain-core`
- `langchain-groq`
- `langchain-openai`
- `python-dotenv`

Install all dependencies via:

```bash
pip install -r requirements.txt
```

---

## 🤝 Contributing

Have suggestions or want to improve this project?  
Pull requests, issues, and feature requests are welcome!

---

## 📜 License

This project is licensed under the **MIT License**.

---

> Built with ❤️ using Streamlit, LangChain, and Groq.
