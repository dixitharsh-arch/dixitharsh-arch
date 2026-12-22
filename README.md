<h1 align="center">Hi, I'm Harsh Dixit 👋</h1>

<p align="center">
  <b>Generative AI and machine learning · Final-year B.Tech CSE at Galgotias University · 450+ LeetCode problems solved</b>
</p>

<p align="center">
  I build generative AI applications in Python, solve DSA problems in C++, and measure what I build.<br>
  <b>Looking for AI/ML and generative AI engineering roles, graduating 2027.</b>
</p>

<p align="center">
  <a href="mailto:dixitndaharsh823@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://linkedin.com/in/harsh-dixit-2a0943307"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="https://leetcode.com/u/dix_harsh/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"></a>
  <a href="https://codolio.com/profile/dix_harsh"><img alt="Codolio" src="https://img.shields.io/badge/Codolio-2F855A?style=for-the-badge"></a>
</p>

---

## 👨‍💻 About me

- 🎓 B.Tech in Computer Science & Engineering, **Galgotias University** (2023–2027)
- ✨ Hands-on with **generative AI**: RAG pipelines, LLM applications, MCP servers and chatbots
- 🧠 Foundation in **deep learning and NLP**: neural networks, sequence models and transformers
- 🧩 Regular problem solver, with an **88-day best streak** on LeetCode
- 📍 Greater Noida, India

---

## 🧩 Data structures & algorithms

<p align="center">
  <a href="https://leetcode.com/u/dix_harsh/"><img width="500" alt="Harsh's LeetCode statistics and activity over the last year" src="https://leetcard.jacoblin.cool/dix_harsh?theme=light,dark&ext=heatmap"></a>
</p>

| LeetCode | | All platforms | |
|---|---|---|---|
| Problems solved | **451** | Problems solved | **676** |
| Medium and hard | **328** | Contests entered | **19** |
| Contest rating | **1,663** (top 17.4%) | Active days | **269** |
| Badge | **200 Days 2026** | Best streak | **97 days** |

**Topics I've practised most on LeetCode, mainly in C++**

| Topic | Solved | Topic | Solved |
|---|---|---|---|
| Arrays | 270 | Math | 77 |
| Strings | 122 | Greedy | 70 |
| Hash tables | 107 | Sorting | 63 |
| Dynamic programming | 79 | Backtracking | 17 |

I also compete on **Codeforces, CodeChef and AtCoder**.

<sub>The card updates by itself. Table figures are from LeetCode and Codolio, December 2026.</sub>

---

## ✨ Generative AI

| What I work on | Where I've used it |
|---|---|
| **Retrieval-augmented generation (RAG)** | [DocuMind 2.0](https://github.com/dixitharsh-arch/documind2): hybrid search, reranking and answers with sources |
| **LLM pipelines** | DocuMind 2.0, with LangGraph and a relevance check |
| **LLM evaluation** | DocuMind 2.0, with RAGAS and LangSmith tracing |
| **Tool use with MCP** | [Claude Terminal MCP Server](https://github.com/dixitharsh-arch/claude-terminal-mcp) |
| **Structured output** | [Movie Information Extractor](https://github.com/dixitharsh-arch/movie-extractor-app): JSON checked with Pydantic |
| **Voice and multilingual chat** | [College Voice Chatbot](https://github.com/dixitharsh-arch/CollegeChatbot), in 13 languages |
| **Prompt engineering** | [Chameleon Chat](https://github.com/dixitharsh-arch/chameleon_chat): a chatbot with any personality you choose |

**Models and APIs used:** OpenAI · Google Gemini · Llama 3 on Groq · Mistral AI

---

## 🚀 Featured project: [DocuMind 2.0](https://github.com/dixitharsh-arch/documind2)

**Ask your documents anything, and get answers you can check.** DocuMind reads PDF, DOCX, TXT and CSV files, answers only from what they say, and cites the file and page.

<p align="center">
  <a href="https://github.com/dixitharsh-arch/documind2"><img width="760" alt="DocuMind chat showing an answer with its file and page, then the same answer served from the cache" src="https://raw.githubusercontent.com/dixitharsh-arch/documind2/main/docs/demo.png"></a>
</p>

```mermaid
flowchart LR
    Q["Question"] --> C{"Safe match in cache?"}
    C -- yes --> R["Cached answer"]
    C -- no --> S["Meaning search + BM25"]
    S --> K["Cross-encoder reranking"]
    K --> G{"Relevant passage?"}
    G -- yes --> A["Answer with file and page"]
    G -- no --> N["Not found in the document"]
```

| What I measured | Result |
|---|---|
| Right page in the top 3 results | **18 of 18** questions |
| Right page ranked first | **89%**, up from 44% before reranking |
| Unrelated questions refused | **10 of 10** |
| Automated tests | **82** |

- **Retrieval:** Qdrant and BM25 hybrid search with cross-encoder reranking
- **Pipeline:** LangGraph, with a relevance check that avoids guessing
- **Backend:** FastAPI, PostgreSQL accounts, login rate limits and safe answer caching in Redis
- **Evaluation:** RAGAS testing exposed answers cut off at page breaks, which I then fixed
- **Setup:** API, chat app, Redis and PostgreSQL start together with Docker Compose

<sub>Search and refusal results come from one 28-page document, so they are a first check, not a benchmark.</sub>

---

## 🛠 More projects

### 🖥 [Claude Terminal MCP Server](https://github.com/dixitharsh-arch/claude-terminal-mcp)
Lets Claude Desktop run terminal commands from plain English requests. It combines a language model's reasoning with real actions on a computer, in 36 lines of Python.<br>
`Python` `FastMCP` `Model Context Protocol`

### 🗣 [College Voice Chatbot](https://github.com/dixitharsh-arch/CollegeChatbot)
Answers student questions by text or voice in 13 languages, with a student login and personal timetable.<br>
`Python` `Gemini API` `Streamlit` `SQLite`

### 🎬 [Movie Information Extractor](https://github.com/dixitharsh-arch/movie-extractor-app)
Turns a paragraph about a film into structured JSON, checked against a fixed format.<br>
`LangChain` `Pydantic` `Groq` `Streamlit`

### 📉 [Customer Churn Prediction](https://github.com/dixitharsh-arch/ANN-classification-Churn-Prediction)
A neural network that estimates whether a bank customer will leave, reaching 85.8% cross-validation accuracy.<br>
`TensorFlow` `scikit-learn` `Streamlit`

**Also:** [Chameleon Chat](https://github.com/dixitharsh-arch/chameleon_chat) · [careBUDDy backend](https://github.com/dixitharsh-arch/careBUDDy-backend) · [LSTM next word prediction](https://github.com/dixitharsh-arch/LSTM) · [RNN sentiment analysis](https://github.com/dixitharsh-arch/rnn)

---

## 🧠 Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Generative AI and LLMs**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![FastMCP](https://img.shields.io/badge/FastMCP-5B21B6?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-3B5BDB?style=for-the-badge)

RAG · prompt engineering · model inference · context handling · RAGAS evaluation · knowledge graphs (basics)

**Deep learning**

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

Neural networks · sequence models · transformers · NLP pipelines

**Backend and tools**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

---

## 💼 Experience

**AI Intern, Creanovation Technologies** (remote) · July to October 2025

- Built chatbot modules and dashboards with Streamlit
- Connected conversational pipelines using LangChain and Hugging Face models
- Improved backend workflows with Python, SQL and pandas
- Helped evaluate model outputs and refine prompts for more consistent results

---

## 🏆 Achievements and certifications

- **Smart India Hackathon 2025 pre-qualifier:** ranked 54 of 519 teams
- **Top Achiever, Job Fair 2.0 (Simulation):** School of Lifelong Learning, Galgotias University
- **ICCSAI 2025:** participant
- **National Children's Science Congress:** KVS regional and inter-regional levels (2016–17)
- **NVIDIA:** Fundamentals of Deep Learning (2025)
- **Generative AI:** LangChain and Hugging Face specialisations
- **Data science:** Machine Learning Bootcamp and NLP Pipelines

---

<p align="center">
  <b>Hiring for an AI/ML role, or want to talk about a project?</b><br>
  <a href="mailto:dixitndaharsh823@gmail.com">dixitndaharsh823@gmail.com</a>
</p>
