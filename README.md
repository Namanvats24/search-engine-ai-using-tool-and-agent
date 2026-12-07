<div align="center">

# 🔎 LangChain Search Engine Chatbot

**A Streamlit chatbot that answers questions by searching the web, Wikipedia and Arxiv. A LangChain ReAct agent powered by an LLM on Groq picks the right tool and shows its thoughts and actions live in the chat.**

<br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />

</div>

---

## ✨ Features

- Chat interface with conversation display
- The agent chooses the right tool for each question:
  - **DuckDuckGo** for general web search
  - **Wikipedia** for background knowledge
  - **Arxiv** for research papers
- **Live display of the agent's reasoning** using `StreamlitCallbackHandler`
- Choose between two Groq models from the sidebar
- Groq API key entered in the sidebar and never stored in the code

## ⚙️ How It Works

```
Question -> ReAct agent (Groq LLM)
               |-- thinks: which tool fits?
               |-- DuckDuckGo  (web search)
               |-- Wikipedia   (background knowledge)
               |-- Arxiv       (research papers)
               v
        observes results -> repeats if needed -> final answer
```

1. You enter your Groq API key and pick a model in the sidebar
2. You ask a question
3. The ReAct agent decides which tool to call, reads the result, and decides whether to search again or answer
4. Each thought and action is streamed into the chat as it happens, followed by the final answer

## 🛠️ Tech Stack

| Component | Tool |
|:--|:--|
| UI | Streamlit |
| Framework | LangChain (0.3.x) |
| LLM | Groq (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`) |
| Search tools | DuckDuckGo (`ddgs`), Wikipedia, Arxiv |

## 📁 Project Structure

```
.
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── .env.example        # Example environment file
├── .gitignore
└── README.md
```

## 💻 Run Locally

Requires **Python 3.10 or newer** and a [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/Namanvats24/LangChain-Search-Engine-Chatbot.git
cd LangChain-Search-Engine-Chatbot

python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python -m streamlit run app.py
```

Then open http://localhost:8501 and:

1. Enter your **Groq API key** in the sidebar
2. Pick a model from the **Model** dropdown
3. Ask a question, for example *"What is machine learning?"* or *"Find recent papers on RAG."*

### Optional: load the key from `.env`

Copy `.env.example` to `.env` and add your key:

```
GROQ_API_KEY=your_groq_api_key_here
```

The sidebar field is then filled in automatically. Never commit your `.env` file.

## 🩺 Troubleshooting

- **`ImportError: cannot import name 'initialize_agent'`:** you have LangChain 1.0 or newer. Install `langchain<1.0`
- **`Could not import ddgs`:** run `pip install -U ddgs`
- **`model_not_found` (404) error:** Groq retires models often. Pick a current one from https://console.groq.com/docs/models and update the model list in `app.py`
- **`No module named streamlit`:** activate your virtual environment, then use `python -m streamlit run app.py`

## 🔒 Security

Do not upload your API key or `.env` file to GitHub. Your `.gitignore` should contain:

```
.env
venv/
__pycache__/
*.pyc
```

## ⚠️ Limitations

- Answers are only as good as what the search tools return, and the agent can pick the wrong tool or give a wrong answer
- Free search tools can be rate limited, so a query may occasionally fail
- Each message is handled on its own, and there is no long-term memory

## 👤 Author

**Naman Vats**

[![GitHub](https://img.shields.io/badge/GitHub-Namanvats24-bd93f9?style=flat-square&logo=github&logoColor=white&labelColor=282a36)](https://github.com/Namanvats24)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Naman_Vats-ff79c6?style=flat-square&logo=linkedin&logoColor=white&labelColor=282a36)](https://www.linkedin.com/in/naman-vats-191954340)

---

<p align="center">⭐ If you like this project, give it a star! ⭐</p>
