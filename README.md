# 🤖 Computing Historian AI Agent

> An AI-powered conversational assistant built with **Microsoft Azure AI Foundry** and the **OpenAI Responses API** to answer questions about the history of computing and technology.

---

## 📖 Overview

**Computing Historian AI Agent** is a Python-based web application that demonstrates how to build and interact with a custom AI agent using **Microsoft Azure AI Foundry**. The project combines Azure Identity authentication with the OpenAI Responses API to create an intelligent assistant capable of engaging in educational conversations about the evolution of computers, programming languages, and influential figures in technology.

This project was developed as part of my learning journey in **AI Engineering and Agentic AI Systems**.

---

## ✨ Features

- 💬 Interactive web-based chat interface
- 🧠 AI assistant specialized in the history of computing
- 🔐 Secure authentication with Azure Entra ID
- ⚡ Powered by Microsoft Azure AI Foundry
- 📝 Maintains conversation history
- 🌐 Built using Python and Flask
- 🚀 Easy to extend for educational and hackathon projects

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|----------|
| Python | Backend development |
| Flask | Web framework |
| Microsoft Azure AI Foundry | AI agent hosting |
| OpenAI Responses API | AI conversations |
| Azure Identity SDK | Secure authentication |
| HTML/CSS | User interface |

---

## 📂 Project Structure

```text
computing-historian-agent/
│
├── app.py                  # Main Flask application
├── agent_client.py         # Azure AI Foundry client logic
├── requirements.txt        # Project dependencies
├── static/                 # CSS and static files
├── templates/              # HTML templates
├── .gitignore              # Git ignore rules
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/IrfanKhan154/computing-historian-agent.git
cd computing-historian-agent
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux/macOS**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and add your Azure AI Foundry Responses endpoint:

```env
AGENT_ENDPOINT=YOUR_AZURE_AI_FOUNDRY_RESPONSES_ENDPOINT
```

### 5. Run the application

```bash
python app.py
```

Open your browser and navigate to:

```
http://127.0.0.1:5000
```

---

## 🎯 Learning Objectives

This project demonstrates:
- Building AI agents with Microsoft Azure AI Foundry
- Integrating the OpenAI Responses API
- Azure Entra ID authentication
- Developing AI-powered web applications with Python and Flask

---

## 🔒 Security

Sensitive files such as `.env`, virtual environments, and cache files are excluded from version control using `.gitignore`.

---

## 🌱 Future Improvements

- Add Retrieval-Augmented Generation (RAG)
- Connect to external knowledge sources
- Support multiple AI agents
- Add chat export functionality
- Deploy to Azure App Service

---

## 👨‍💻 Author

**Irfan Uddin**  
BS Mathematics Graduate | AI & Data Analytics Enthusiast

- 🌟 Interested in Artificial Intelligence, Data Analytics, and Agentic AI Systems
- ☁️ Learning Microsoft Azure AI and Python development
- 🚀 Building practical AI and data science projects

GitHub: **https://github.com/IrfanKhan154**

---

## 🙏 Acknowledgements

- Microsoft Learn
- Microsoft Azure AI Foundry
- Azure OpenAI Service
- Python and Flask open-source communities

---

## 📄 License

This project is provided for educational and portfolio purposes.

---

⭐ **If you found this project interesting, consider giving the repository a star!**
