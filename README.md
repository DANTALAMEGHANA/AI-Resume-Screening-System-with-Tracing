# 🤖 AI Resume Screening System with LangChain & LangSmith

## 📌 Overview
This project is an AI-powered Resume Screening System that evaluates candidates based on a given job description.  
It uses Large Language Models (LLMs) to extract skills, compare them with job requirements, assign a score, and provide an explanation.

---

## 🎯 Objective
- Build an AI-based resume evaluator
- Implement modular pipeline using LangChain
- Enable tracing and debugging using LangSmith
- Generate explainable outputs (score + reasoning)

---

## 🛠️ Tech Stack
- Python
- LangChain
- LangSmith
- OpenAI API
- Google Colab

---

## 🔄 Pipeline Flow

Resume → Skill Extraction → Matching → Scoring → Explanation → Output

---

## ⚙️ Features

✔ Extracts skills, experience, and tools from resume  
✔ Matches resume with job description  
✔ Assigns score (0–100)  
✔ Provides detailed explanation  
✔ Tracks execution using LangSmith  
✔ Debugging with prompt improvement  

---

## 📥 Inputs

### Job Description
- Python  
- Machine Learning  
- NLP  
- Pandas, NumPy  
- 2+ years experience  

### Resumes
1. Strong Candidate  
2. Average Candidate  
3. Weak Candidate  

---

## 📤 Outputs

For each resume, system generates:

- ✅ Match Score (0–100)  
- ✅ Matching Skills  
- ✅ Missing Skills  
- ✅ Explanation (Why this score was given)  

---

## 🧠 Prompt Engineering

- Clear instructions used in prompts  
- Strict rule added:
  > Do NOT assume skills not present in the resume  
- Reduced hallucination using constraints  

---

## 🔍 LangSmith Integration

LangSmith is used for:

- Tracing each pipeline step  
- Monitoring LLM outputs  
- Debugging incorrect responses  

### Observations:
- Each step (Extract, Match, Score, Explain) is tracked  
- Multiple runs recorded for different resumes  

---

## 🐞 Debugging

### Issue:
Model was inferring skills not present in resume  

### Fix:
Added strict constraint in prompt:


## 🔗 Author
Dantala Meghana
