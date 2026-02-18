# Financial Document Analyzer - Project Overview

## 🚀 Project Introduction
The **Financial Document Analyzer** is a sophisticated Full-Stack AI application designed to automate the complex task of analyzing financial reports (like 10-k filings, earnings reports, etc.). By leveraging a team of specialized AI agents, it transforms dense PDF documents into actionable investment insights, risk assessments, and financial health reports.

This project was built to solve the problem of information overload in financial analysis, allowing users to get a professional-grade deep dive into any company's performance in seconds rather than hours.

---

## 🌟 Key Features
*   **Multi-Agent AI Analysis**: It's not just one AI; it's a "crew". We use distinct agents for Financial Analysis, Investment Advice, and Risk Assessment to ensure depth and accuracy.
*   **Resilient AI Intelligence**: Utilizes a robust dual-model system.
    *   **Primary**: Google's **Gemini 2.5 Flash** for speed and high-context understanding.
    *   **Fallback**: **DeepSeek R1** (via NVIDIA API) ensures the system works even if the primary model fails.
*   **Document Processing**: Seamlessly ingests PDF documents, extracts text, and processes them contextually.
*   **User History & Auth**: Secure user registration and login (JWT-based) with a persistent history of all past analyses stored in MongoDB.
*   **Interactive Querying**: Users can ask specific questions about the document, not just get a generic summary.

---

## 🏗️ Technical Architecture & Stack

### **Backend Core**
*   **Framework**: **FastAPI** (Python) - Chosen for its high performance, native async support, and automatic API documentation.
*   **Language**: Python 3.12.8.
*   **Authentication**: OAuth2 with Password Flow + JWT tokens (`python-jose`, `passlib`) for secure access.

### **Data Layer**
*   **Database**: **MongoDB** - A NoSQL database used to store user profiles and analysis history. Its flexibility is perfect for storing variable-length JSON analysis results.

### **AI & Agentic Workflow**
This is the heart of the application. We implemented a **Custom Agent Orchestration System** (inspired by frameworks like CrewAI) to manage the workflow:

1.  **The Agents**:
    *   `FinancialAnalystAgent`: Reads the raw PDF and extracts key metrics (Revenue, Net Income, Margins, Debt-to-Equity).
    *   `RiskAssessorAgent`: Scans the data for market, operational, and regulatory risks.
    *   `InvestmentAdvisorAgent`: Synthesizes the findings from the previous two agents to provide a final "Buy", "Hold", or "Sell" recommendation with rationale.

2.  **The LLM Engine**:
    *   Uses `google-generativeai` SDK for Gemini.
    *   Uses `openai` SDK (pointed at NVIDIA's endpoint) to access DeepSeek R1.
    *   **Smart Fallback Logic**: The system automatically switches to the fallback model if the primary one errors out, ensuring high reliability.

3.  **Tools**:
    *   `pypdf`: For robust PDF text extraction.
    *   Custom Prompt Engineering: Specialized prompts for each agent to ensure output follows a strict, professional format.

---

## 🔄 How It Works (The Flow)
1.  **Upload**: User authenticates and uploads a PDF via the API/Frontend.
2.  **Orchestration**: The `CustomCrew` receives the file.
3.  **Phase 1 - Analysis**: The **Financial Analyst** agent reads specific sections, calculates growth metrics and margins.
4.  **Phase 2 - Risk**: Parallel or sequential processing by the **Risk Assessor** to identify potential downsides (e.g., "high debt", "regulatory uncertainty").
5.  **Phase 3 - Advisory**: The **Investment Advisor** reviews all generated data and formulates a strategy.
6.  **Result**: A consolidated JSON response is sent back to the user and saved to the database.

---

## 💡 Why This Tech Stack?
*   **FastAPI vs Django/Flask**: We chose FastAPI for its speed (Starlette-based) and modern Python type hinting integration, which makes the code cleaner and less bug-prone.
*   **MongoDB**: Financial reports vary wildly in structure. A rigid SQL schema would have been too extracting. MongoDB allows us to dump the complex, nested JSON analysis results directly.
*   **Agentic Approach**: A single LLM prompt often hallucinates or misses details when asked to do too much. Breaking it down into "Specialists" (Analyst, Risk, Advisor) significantly improves the quality and accuracy of the final output.

## 🔮 Future Roadmap
*   **RAG Implementation**: Adding a Vector Database (like Pinecone or FAISS) to allow chatting with the document using semantic search.
*   **Graph Generation**: Automatically generating charts/graphs for the extracted financial metrics.
*   **Multi-File Analysis**: Comparing two companies side-by-side.
