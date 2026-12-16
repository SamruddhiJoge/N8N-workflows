# 🤖 AI-Powered Customer Support Email Automation

## 📌 Overview
An AI-powered customer support workflow built using n8n that automatically classifies incoming emails, generates relevant responses using Google Gemini, and replies to customers using Gmail.

## 🛠️ Technologies Used
- n8n – Workflow automation
- Google Gemini – AI-powered email classification and response generation
- Gmail – Email integration
- Pinecone – Knowledge base and FAQ retrieval
- Google Sheets – Email and response logging
- Gemini Embeddings – Semantic search

## ⚙️ Workflow
1. Gmail Trigger detects incoming emails.
2. Text Classifier categorizes emails into customer support and others.
3. AI Agent generates relevant responses using the Pinecone knowledge base.
4. Gmail labels and replies to customer support emails.
5. Google Sheets stores email replies and other emails.

## ✨ Key Features
- Automatic email classification.
- AI-generated customer support replies.
- Knowledge base integration for FAQ retrieval.
- Automatic Gmail replies and labeling.
- Google Sheets record management.
