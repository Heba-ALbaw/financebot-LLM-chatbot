# 💰 FinanceBot AI
### An AI-Powered Personal Finance Assistant

FinanceBot AI is an intelligent personal finance chatbot built with Python, Ollama, and Qwen 2.5 3B. It allows users to interact with their financial data using natural language, making it easier to record transactions, monitor expenses, manage budgets, and understand personal finance concepts.

Instead of relying entirely on predefined keyword-based rules, FinanceBot uses a Large Language Model (LLM) to interpret user messages and identify their financial intent. Python handles the application's business logic, calculations, validation, and database operations.

---

## 📌 Project Overview

Managing personal finances often requires manually tracking income, expenses, and budgets. FinanceBot AI aims to simplify this process through a conversational interface.

Users can communicate with the chatbot naturally. For example:

- "I spent 25 on lunch."
- "I received 2000 salary."
- "What is my balance this month?"
- "Show my recent transactions."
- "Set my food budget to 300."
- "Explain compound interest."

FinanceBot interprets these messages and performs the appropriate operation when the required information is available.

## ✨ Key Features

- **Natural Language Understanding:** Uses Qwen 2.5 3B to interpret user messages.
- **Expense Tracking:** Record expenses through conversational messages.
- **Income Tracking:** Record salary and other income.
- **Balance Calculation:** Retrieve monthly income, expenses, and remaining balance.
- **Transaction History:** View previously recorded financial transactions.
- **Budget Management:** Create and manage category-based budgets.
- **Financial Education:** Generate explanations of general personal finance concepts.
- **Persistent Data Storage:** Uses SQLite to store transactions and budgets.
- **Automated Testing:** Includes unit tests for core agent and database functionality.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Ollama | Local LLM runtime |
| Qwen 2.5 3B | Natural language understanding |
| SQLite | Financial data storage |
| Streamlit | Web application interface |
| Gradio | Interactive chatbot interface in the Google Colab prototype |
| Requests | Communication with the Ollama API |
| Pytest | Automated testing |
| Google Colab | Cloud-based development and experimentation |
| Git & GitHub | Version control and project hosting |

## 🏗️ System Architecture

FinanceBot AI separates natural language understanding from business logic and database operations.

```text
              User
                |
                v
        Chatbot Interface
        (Streamlit / Gradio)
                |
                v
          FinanceBot Agent
                |
                v
       Ollama REST API
                |
                v
          Qwen 2.5 3B
                |
                v
        Intent Extraction
                |
                v
       Python Business Logic
                |
          +-----+-----+
          |           |
          v           v
    Transaction     Budget
     Operations    Operations
          |           |
          +-----+-----+
                |
                v
          SQLite Database
```

### Architecture Components

**1. User Interface**

Provides a conversational interface through which users submit financial requests and receive responses.

**2. FinanceBot Agent**

Acts as the central component of the application. It receives user messages, requests intent extraction, validates the extracted information, and routes requests to the appropriate business operation.

**3. Ollama and Qwen 2.5 3B**

Ollama runs the language model locally. Qwen interprets natural language messages and helps identify the user's intended action and relevant information.

**4. Python Business Logic**

Handles transaction processing, input validation, financial calculations, and budget management. Financial calculations are performed by Python rather than delegated to the language model.

**5. SQLite Database**

Stores financial transactions and budget information for later retrieval.

## 📂 Project Structure

```text
financebot-ai/
│
├── app.py
│
├── financebot/
│   ├── __init__.py
│   ├── agent.py
│   ├── config.py
│   ├── database.py
│   ├── ollama_client.py
│   └── prompts.py
│
├── tests/
│   ├── conftest.py
│   ├── test_agent.py
│   └── test_database.py
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── TEST_PLAN.md
│   └── USER_GUIDE.md
│
├── data/
│   └── .gitkeep
│
├── .env.example
├── .gitignore
├── requirements.txt
├── run_windows.bat
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Before running the application, make sure you have:

- Python 3.10 or later.
- Git.
- Ollama installed.
- Sufficient available memory to run the selected language model.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/financebot-ai.git
```

Navigate to the project directory:

```bash
cd financebot-ai
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create your local environment file from the example:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

Review the `.env` file and configure the Ollama connection and model settings if necessary.

The default model is:

```text
OLLAMA_MODEL=qwen2.5:3b
```

### 5. Install and Download the Language Model

Install Ollama from:

https://ollama.com/download

Download the Qwen model:

```bash
ollama pull qwen2.5:3b
```

Make sure the Ollama service is running before starting FinanceBot.

### 6. Run the Application

```bash
streamlit run app.py
```

The application should open in your browser.

## ☁️ Running in Google Colab

FinanceBot can also be experimented with in Google Colab.

The Colab workflow involves:

1. Installing Ollama in the Colab runtime.
2. Starting the Ollama server.
3. Downloading the Qwen 2.5 3B model.
4. Uploading and extracting the project files.
5. Installing Python dependencies.
6. Initializing the FinanceBot agent.
7. Connecting a Gradio chat interface to the agent.

The Gradio interface can be exposed through a temporary public URL using:

```python
demo.launch(share=True)
```

**Important:** Google Colab sessions are temporary. The model, running services, and local SQLite database may need to be restored after a runtime reset. A temporary Gradio URL is not a permanent application deployment.

## 💬 Example Conversations

| User Message | Expected Bot Action |
|---|---|
| I spent 25 on lunch | Record an expense |
| I received 2000 salary | Record income |
| What is my balance this month? | Calculate monthly balance |
| Show my recent transactions | Retrieve transaction history |
| Set my food budget to 300 | Save a category budget |
| Explain compound interest | Generate a financial explanation |

### Example Interaction

**User:**
"I spent 25 on lunch."

**Expected FinanceBot response:**

"Your expense of 25 for lunch has been recorded successfully."

The application should also store the transaction in the SQLite database with the appropriate amount, category, and transaction type.

## 🧪 Testing

Testing is an important part of the FinanceBot development process.

The project includes automated tests using Pytest to verify core agent and database functionality.

Run the test suite:

```bash
pytest -v
```

### Functional Testing Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC01 | Record an expense | Expense is saved correctly |
| TC02 | Record income | Income is saved correctly |
| TC03 | Retrieve monthly balance | Correct monthly summary is displayed |
| TC04 | Retrieve recent transactions | Transactions are retrieved |
| TC05 | Set a budget | Budget is saved successfully |
| TC06 | Ask a general finance question | Relevant explanation is generated |

Additional negative tests should verify incomplete messages, invalid amounts, unsupported requests, and duplicate submissions.

## 🔐 Security and Limitations

FinanceBot AI is an educational and portfolio project, not a production-ready financial application.

Current considerations include:

- The application does not provide professional financial advice.
- The SQLite database is not encrypted by default.
- Authentication and multi-user access controls are not implemented.
- A local database stored in Google Colab is not permanent.
- Language model outputs may occasionally be inaccurate.
- Transaction confirmation and stronger safeguards should be implemented before handling real financial data.

**Use fictional financial data during testing and demonstrations. Do not upload real financial records, passwords, API keys, or sensitive information to GitHub.**

## 🚀 Future Improvements

Planned enhancements include:

- Transaction confirmation before saving financial records.
- Improved intent recognition and entity extraction.
- More robust input validation and error handling.
- Automated AI response and intent recognition tests.
- Financial dashboards and spending visualizations.
- Monthly and category-based spending reports.
- User authentication and secure data management.
- Persistent cloud database integration.
- Deployment as a publicly accessible web application.

## 🎯 Project Objectives and Learning Outcomes

This project demonstrates practical experience with:

- Building an LLM-powered application.
- Integrating a locally hosted language model through an API.
- Designing a Python-based agent architecture.
- Processing natural language into structured actions.
- Implementing database operations with SQLite.
- Building conversational user interfaces.
- Writing and executing automated tests.
- Managing a software project using Git and GitHub.

## 👩‍💻 Author

**YOUR NAME**

Aspiring AI / Software Engineer | QA Engineer

GitHub: https://github.com/YOUR_USERNAME

---

*FinanceBot AI — Making personal finance management more conversational and accessible.*
