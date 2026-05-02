# 🤖 AI Chat Agent Workflow (n8n)

## 📌 Overview

This project contains an AI-powered chat workflow built using **n8n**.
The workflow acts as an intelligent conversational agent that can respond to user queries, maintain short-term memory, and fetch real-time information from external sources.

---

## ⚙️ Features

* 💬 Chat-based interaction via webhook trigger
* 🧠 Context-aware responses using memory buffer
* 🔍 Real-time search using SerpAPI
* 📚 Knowledge retrieval via Wikipedia
* 🤖 AI responses powered by **Google Gemini**

---

## 🧩 Workflow Architecture

### 🔹 Trigger

* **When Chat Message Received**

  * Starts the workflow when a user sends a message
  * Public webhook enabled

### 🔹 Core Processing

* **AI Agent**

  * Central component that processes user input
  * Uses tools and memory to generate responses

### 🔹 AI Model

* **Google Gemini Chat Model**

  * Model: `gemini-2.5-flash`
  * Handles natural language understanding and generation

### 🔹 Memory

* **Simple Memory (Buffer Window)**

  * Stores last 20 interactions
  * Maintains conversational context

### 🔹 Tools

* **SerpAPI**

  * Fetches real-time web search results
* **Wikipedia**

  * Provides factual and informational content

---

## 🔄 Workflow Flow

1. User sends a message
2. Webhook trigger activates workflow
3. Input is passed to AI Agent
4. AI Agent:

   * Uses Gemini model for response
   * Refers to memory for context
   * Calls tools (SerpAPI / Wikipedia) if needed
5. Response is generated and returned to user

---

## 📁 File Structure

```
n8n-workflows/
│
├── ai-chat-agent.json   # Workflow file
├── README.md            # Documentation
```

---

## 🚀 How to Use

### 1. Import Workflow

* Open n8n
* Click **Import**
* Upload the JSON file

### 2. Configure Credentials

You must set up:

* Google Gemini API Key
* SerpAPI Key

⚠️ Credentials are not included in the JSON file for security reasons.

---

## 🔐 Security Notes

* Do NOT expose API keys publicly
* Use n8n credentials manager
* Avoid committing sensitive data to GitHub

---

## 🧪 Status

* Workflow is currently **inactive by default**
* Activate manually in n8n before use

---

## 💡 Use Cases

* Customer support chatbot
* Knowledge assistant
* Crisis response query handler
* Internal automation assistant

---

## 🔧 Customization Ideas

* Add database (for long-term memory)
* Integrate with Slack / WhatsApp
* Add more tools (weather, maps, etc.)
* Connect to your crisis response system

---

## 📜 License

This project is open-source and available for modification and use.

---

## 👨‍💻 Author

Developed as part of an **AI-Driven Software Development Internship**, focusing on workflow automation, intelligent agents, and real-time data integration using n8n.

---
