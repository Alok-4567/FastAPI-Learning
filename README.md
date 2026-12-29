
# FastAPI Learning 🚀

A Python backend development project exploring FastAPI, REST APIs, CRUD operations, and Large Language Model integration using LangChain and Groq.

## 📌 Features

### 1. Student CRUD API
- GET all students
- GET student by ID
- POST new student
- PUT update student
- DELETE student

### 2. AI LLM API
- Integrates FastAPI with LangChain
- Uses Groq LLM
- Accepts user questions through REST API
- Returns AI-generated answers

## 🛠️ Tech Stack

- Python
- FastAPI
- Uvicorn
- Pydantic
- LangChain
- Groq LLM
- Python Dotenv

## 📂 Project Structure

FastAPI-Learning/
├── fastapi_llm.py
├── testfastapi.py
├── requirements.txt
├── .env.example
└── README.md

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Alok-4567/FastAPI-Learning.git
```

Navigate to project:

```bash
cd FastAPI-Learning
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your Groq API key in `.env`.

## ▶️ Run Student API

```bash
uvicorn testfastapi:app --reload
```

## ▶️ Run AI LLM API

```bash
uvicorn fastapi_llm:app --reload
```

## 📖 API Documentation

Open:

http://127.0.0.1:8000/docs

## 👨‍💻 Author

Alok Patel

GitHub: https://github.com/Alok-4567

