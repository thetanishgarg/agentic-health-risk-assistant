# MediRisk: Patient Risk Assessment & Agentic Health Support

Predicts patient health risk with classical ML, then an agent reasons over the profile and retrieved medical guidelines.

**[Live demo](https://medirisk-genai.streamlit.app/)**

## What it does

- Logistic Regression and Decision Tree risk models on structured clinical data
- LangGraph agent with FAISS retrieval over medical guidelines
- Structured health summary with preventive care suggestions, in a Streamlit UI

## Architecture

![System architecture](SystemArchetecture.png)

## Run it

> API keys are not included. Copy the example env file (or create `.env`) and add your own.

```bash
pip install -r requirements.txt
GROQ_API_KEY=your_key streamlit run app.py
```

## Team

Sanchit Garg, Manas Saxena, Tanmay Singh and Tanish Garg. Educational project, not medical advice.
