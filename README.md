🏀 Cymbal Direct – Retail Intelligence with Gemini on Vertex AI
📘 Overview

Cymbal Direct is a retail analytics project that demonstrates how to use Google Cloud’s Gemini models to power data-driven insights in the ecommerce and sneaker retail space.

This project showcases how generative AI can be integrated into an analytics workflow to:

Execute and test Python code dynamically.

Ground AI responses with real-world data using Google Search.

Extract and structure product insights such as competitor pricing and product availability in JSON format.

All development and experimentation were performed in Vertex AI Workbench, combining data analysis and AI-driven automation in a single environment.

🎯 Project Goals

The main objectives of this project were to:

Leverage Gemini’s code execution to automate analytics scripts inside notebooks.

Implement factual grounding with Google Search for retail product data.

Extract structured insights from AI responses using a defined JSON schema.

Demonstrate how AI + data workflows can enhance competitive retail strategies.

🧠 Use Case: Sneaker Market Intelligence

Cymbal Direct focuses on the basketball sneaker segment — analyzing how competitor pricing and availability fluctuate across online stores.
Gemini is used to:

Identify market trends for high-demand products (e.g., Nike Air Jordan series).

Collect structured competitor pricing and product data.

Enhance ecommerce decision-making with accurate, grounded insights.

⚙️ Tech Stack

Google Cloud Vertex AI Workbench (JupyterLab)

Gemini Model (Generative AI) for:

Code execution

Text generation

Grounded responses

Python for data processing and visualization

Google Search Grounding API

JSON Schema for structured response validation

🧩 Key Components
Module	Description
Code Execution	Gemini generates and runs Python code directly in the notebook
Grounding with Search	Integrates real-time product insights from Google Search
Structured Output	Extracts competitor pricing and formats results into JSON
Prompt Engineering	Refines model interactions for domain-specific accuracy
🪄 Workflow Overview
flowchart TD
A[Prompt Input] --> B[Gemini Model]
B --> C[Code Execution / Grounding]
C --> D[Extracted JSON Response]
D --> E[Insights Visualization]

🧪 Example Output
{
  "product_name": "Nike Air Jordan XXXVI",
  "competitor": "Foot Locker",
  "price_usd": 189.99,
  "availability": "In Stock",
  "last_checked": "2025-11-10"
}

🚀 Setup Instructions
1. Environment Setup

Launch Vertex AI Workbench

Open the notebook: gsp524-challenge.ipynb

Select the Python 3 kernel

2. Install Dependencies
pip install google-cloud-aiplatform
pip install google-generativeai

3. Run Notebook

Follow the steps in the notebook:

Import and initialize the Gen AI SDK

Define Gemini tools for code execution

Implement grounding with Google Search

Extract structured data in JSON schema

📊 Insights & Learnings

Generative AI can automate repetitive data analysis tasks.

Grounding ensures that AI outputs are factual and domain-relevant.

Structured JSON schemas make AI responses easier to integrate into analytics dashboards.

Combining Vertex AI and Gemini enables production-ready generative workflows in the cloud.

🔮 Future Enhancements

Integrate pricing data into BigQuery for trend analytics.

Build a Looker Studio dashboard to visualize market changes.

Expand grounding to include customer sentiment and social media trends.

Use Gemini multimodal capabilities for product image analysis.
