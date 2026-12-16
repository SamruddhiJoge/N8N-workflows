# 🍽️ AI-Powered Restaurant Order Management System

## 📌 Overview

An AI-powered restaurant order management system built using **n8n, Google Gemini, and Google Sheets**. This workflow allows customers to interact with an AI chatbot to explore available food items, check their availability, ask restaurant-related questions, and place orders.

The AI Agent retrieves menu and inventory information from Google Sheets, answers customer queries using an FAQ database, and records confirmed orders automatically.

## 🎯 Objectives

- Automate restaurant order management.
- Provide an interactive AI-powered ordering experience.
- Display available food items to customers.
- Accept orders only for available food items.
- Maintain organized customer order records.
- Answer frequently asked restaurant-related questions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-powered chatbot |
| Google Sheets | Inventory, FAQ, and order management |
| Simple Memory | Maintains conversation context |
| AI Agent | Processes customer queries and orders |

## ⚙️ Workflow Architecture

The workflow consists of the following nodes:

| Node | Purpose |
|---|---|
| When Chat Message Received | Starts the chatbot when a customer sends a message. |
| AI Agent | Understands customer requests and manages conversations. |
| Google Gemini Chat Model | Provides AI-powered responses. |
| Simple Memory | Maintains conversational context. |
| Restaurant Inventory | Retrieves food items and their availability from Google Sheets. |
| FAQ | Retrieves restaurant information and answers frequently asked questions. |
| Orders | Stores customer orders in Google Sheets. |

## 🔄 Workflow Execution

1. **Customer Interaction:** The customer starts a conversation through the n8n chat interface.

2. **AI Assistance:** The AI Agent processes the customer's message using Google Gemini.

3. **Menu Display:** The agent retrieves restaurant inventory information from Google Sheets and displays available food items.

4. **Availability Check:** The chatbot checks food availability and accepts orders only for available items.

5. **FAQ Assistance:** Customers can ask questions about the restaurant, which are answered using the FAQ spreadsheet.

6. **Order Collection:** The AI Agent collects customer name, selected food item, and quantity.

7. **Order Storage:** Confirmed order details, order date, and status are stored in the Google Sheets Orders sheet.

## ✨ Key Features

- Interactive AI-powered restaurant chatbot.
- Automatic food menu retrieval.
- Real-time inventory lookup from Google Sheets.
- Food availability checking.
- Restricts ordering to available food items.
- Automated order recording.
- FAQ-based customer assistance.
- Conversational memory for a better ordering experience.

## 📊 Google Sheets Integration

The workflow uses three Google Sheets tabs:

**1. Inventory**
- Stores restaurant food items.
- Maintains food availability information.

**2. FAQ**
- Stores frequently asked questions.
- Provides restaurant-related information.

**3. Orders**
- Customer Name
- Food Item
- Quantity Ordered
- Order Date
- Order Status

## 🚀 Setup and Installation

1. Download the workflow JSON file.
2. Open your n8n instance.
3. Navigate to **Workflows → Import from File**.
4. Import the downloaded JSON file.
5. Configure Google Gemini API credentials.
6. Connect your Google Sheets account.
7. Prepare the Inventory, FAQ, and Orders sheets with the required columns.
8. Verify the AI Agent and Google Sheets tool configurations.
9. Execute the workflow and test the chatbot.

## 🔐 Requirements

- Active n8n instance.
- Google Gemini API credentials.
- Google account with Sheets access.
- Configured inventory, FAQ, and orders spreadsheets.

## 🚧 Future Enhancements

- Integrate a restaurant ordering application or website.
- Add customer contact information collection.
- Implement automated order confirmation emails.
- Add payment gateway integration.
- Introduce order tracking and status updates.
- Implement automatic inventory updates after successful orders.
- Add delivery and table reservation options.



## 📄 License

This project is developed for learning and practical workflow automation purposes.
