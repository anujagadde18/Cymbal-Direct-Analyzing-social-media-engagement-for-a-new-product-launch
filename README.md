# 🏀 Cymbal Direct – Retail Intelligence with Gemini on Vertex AI

## 📘 Overview
**Cymbal Direct** is an applied AI project that explores how **Google Cloud Vertex AI** and **Gemini models** can be used to bring data-driven intelligence to the retail and sneaker ecommerce market.

This project integrates **Generative AI**, **code execution**, and **Google Search grounding** to:
- ⚙️ Dynamically execute and test Python code  
- 🌍 Ground AI responses with real-world product data  
- 📊 Extract and structure insights (like competitor pricing & availability) in JSON format  

All workflows were developed inside **Vertex AI Workbench**, combining AI automation with practical data analytics.

---

## 🎯 Objectives
This project was built to:
1. Automate Python-based analytics with **Gemini’s code execution**  
2. Use **Google Search grounding** for accurate retail product insights  
3. Output structured **JSON-formatted results** for easy downstream integration  

---

## 🧠 Use Case: Sneaker Market Intelligence
The focus is on **basketball sneaker pricing analysis** — helping Cymbal Direct understand competitor strategies and market positioning.

Gemini’s reasoning and grounding capabilities are used to:
- Retrieve competitor pricing for popular models (e.g., *Nike Air Jordan XXXVI*)  
- Compare availability and stock levels  
- Present findings in a clean, structured format  

---

## 🧩 Tech Stack
| Tool | Purpose |
|------|----------|
| 🧱 **Vertex AI Workbench** | Development and code execution |
| 🤖 **Gemini Model** | Code generation, grounding, and structured responses |
| 🐍 **Python** | Data processing and notebook automation |
| 🔎 **Google Search Grounding** | Factual product lookup |
| 🧾 **JSON Schema** | Structured output validation |

---

## ⚙️ Architecture

```mermaid
flowchart TD
A[Prompt Input] --> B[Gemini Model]
B --> C[Code Execution / Grounding]
C --> D[Structured JSON Response]
D --> E[Data Insights / Dashboard]
