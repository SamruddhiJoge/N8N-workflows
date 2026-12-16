## n8n Automation Workflows ##
A collection of automation workflows built using n8n to simplify everyday tasks, connect different applications, and improve productivity through AI-powered automation and workflow integration.

This repository contains individual n8n projects demonstrating practical automation use cases involving email management, customer support, data collection, and restaurant order management.
Projects Included
1. AI-Powered Customer Support Email Automation
An automated customer support system that processes incoming emails, classifies them into customer support and other categories, and generates AI-powered responses.

Key Features:
- Automatically monitors incoming Gmail messages.
- Classifies emails using AI.
- Generates context-aware replies using a knowledge base.
- Uses Pinecone for FAQ and knowledge retrieval.
- Sends replies through Gmail.
- Stores email records and responses in Google Sheets.
Technologies: n8n, Google Gemini, Gmail, Pinecone, Google Sheets.
2. Email to Google Sheets Automation
An automated contact form workflow that collects user information, stores it in Google Sheets, and sends an email notification.

Key Features:
- Collects name, email address, and phone number through an n8n form.
- Automatically stores submitted details in Google Sheets.
- Updates existing records when the matching name is found.
- Sends an automated email to the submitted email address.
Technologies: n8n, n8n Forms, Google Sheets, Gmail.
3. AI-Powered Restaurant Order Management System
An interactive AI chatbot that helps customers explore restaurant food items, check availability, ask questions, and place orders.

Key Features:
- Provides food menu information through Google Sheets.
- Checks food availability using restaurant inventory data.
- Answers customer questions using an FAQ sheet.
- Accepts orders for available food items.
- Records customer names, food items, quantities, dates, and order statuses in Google Sheets.
- Uses conversational memory to maintain chat context.
Technologies: n8n, Google Gemini, AI Agent, Google Sheets, Simple Memory.
Technologies & Tools
- Workflow Automation: n8n
- AI & LLM: Google Gemini
- Email Automation: Gmail
- Data Storage: Google Sheets
- Vector Database: Pinecone
- AI Memory: n8n Simple Memory
- Integrations: n8n Forms and application integrations
Repository Structure
n8n-automation-workflows/
│
├── customer-support-email-automation/
│   ├── workflow.json
│   └── README.md
│
├── email-to-google-sheets/
│   ├── workflow.json
│   └── README.md
│
├── restaurant-order-management/
│   ├── workflow.json
│   └── README.md
│
└── README.md
Each project folder contains its own workflow JSON file and documentation.
How to Use
1. Clone or download this repository.
2. Open your n8n instance.
3. Import the required workflow JSON file.
4. Configure the necessary credentials and application integrations.
5. Set up the required Google Sheets, Gmail, Gemini, or Pinecone connections.
6. Execute the workflow and test its functionality.
Purpose of This Repository
The purpose of this repository is to explore practical workflow automation using n8n, integrate AI into real-world applications, reduce repetitive manual tasks, and demonstrate how different tools and services can work together through automated workflows.
