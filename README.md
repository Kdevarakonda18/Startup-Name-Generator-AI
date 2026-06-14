# AI Startup Name Generator & Website Builder 🚀

An end-to-end LLM-powered system that generates startup names, checks domain availability, and builds AI-generated websites from user descriptions.

---

## 🔹 Overview

This project fine-tunes a lightweight LLM to generate unique startup names using cleaned company data, validates domain availability, and automatically creates startup websites using Gemini.

---

## 🔹 Workflow

1. Load Top-1000 Indian companies dataset (CSV)
2. Clean data:
   - Remove missing rows  
   - Keep only company name + description  
   - Remove company names from descriptions (prevent data leakage)
3. Convert dataset to JSON for LLM compatibility
4. Fine-tune `unsloth/Phi-3-mini-4k-instruct-bnb-4bit`
5. Generate startup names from user descriptions
6. Check domain availability using Python WHOIS
7. Pass selected name + description to Gemini API
8. Auto-generate startup website using prebuilt prompt templates

---

## 🔹 Tech Stack

- Python  
- UnsLoTH (Phi-3 Mini)  
- Gemini API  
- WHOIS  
- Pandas  
- JSON  

---

## 🔹 Key Features

- Fine-tuned LLM for startup name generation  
- Data leakage prevention  
- Real-time domain availability checking  
- AI-powered website generation  
- Fully automated pipeline  

---

## 🔹 Example Use Case

Input: Startup idea description  
Output:
- AI-generated startup name  
- Domain availability status  
- Complete website content  

---

## 🔹 Future Improvements

- UI frontend  
- Multiple name suggestions  
- Hosting deployment  
- Brand logo generation  

---

⭐ If you found this useful, feel free to star the repo!
