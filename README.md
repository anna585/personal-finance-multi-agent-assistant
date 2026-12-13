# Personal Finance Consultant – Multi-Agent AI System

A multi-agent AI Personal Finance Consultant built with **LangGraph**, **LangChain**, **OpenAI**, and **Retrieval-Augmented Generation (RAG)**.

The project was developed as an individual assignment for the **AI Agents & Integrations for Developers** course. It demonstrates how multiple AI agents can collaborate, use external tools, maintain conversational memory, and incorporate human feedback through a Human-in-the-Loop workflow.

## Project Overview

The Personal Finance Consultant answers financial questions using information retrieved from the CFPB *Your Money, Your Goals* financial empowerment toolkit.

The system combines document retrieval with financial calculations and personalized recommendations.

The workflow contains two specialized AI agents:

- **Research Agent** – retrieves relevant information from the PDF knowledge base and uses financial tools when calculations are required.
- **Advisor Agent** – transforms the research results into a clear and practical financial recommendation.

Before the result is finalized, a **Human-in-the-Loop (HITL)** review step allows the user to approve, revise, or reject the proposed response.

## Key Features

- Multi-agent workflow built with LangGraph
- PDF-based Retrieval-Augmented Generation (RAG)
- Chroma vector database
- Hugging Face embeddings
- Dedicated Research and Advisor agents
- PDF retrieval tool
- Financial calculation tool
- LangGraph conversational memory
- Persistent financial profile during the running session
- Human-in-the-Loop review
- Approval, revision, and rejection workflows
- User profile validation
- Separate conversation threads and user profiles
- Secure API key handling through Google Colab Secrets

## Architecture

The main workflow follows this structure:

```text
User Request
     |
     v
Profile Update Detection
     |
     v
Research Agent
     |
     |---- PDF Retrieval Tool
     |---- Financial Calculator Tool
     |
     v
Advisor Agent
     |
     v
Human Review
   /   |    \
Approve Revise Reject
   |      |      |
   |      +--> Advisor Agent
   |             |
   |        Human Review
   |             
   v
Save Profile
   |
   v
Remember Conversation
   |
   v
Final Response
```

LangGraph manages the workflow state and routing between the individual components.

## Retrieval-Augmented Generation

The project uses a PDF document as its financial knowledge base:

**CFPB – Your Money, Your Goals: Financial Empowerment Toolkit**

The document is:

1. Loaded and split into smaller text chunks.
2. Converted into vector embeddings.
3. Stored in Chroma.
4. Retrieved according to the user's question.
5. Supplied to the Research Agent as grounded context.

The retrieval functionality is exposed to the AI system as a tool.

## Tools

### PDF Retrieval Tool

Searches the financial empowerment toolkit and returns relevant document content for the Research Agent.

### Financial Calculator

Performs financial calculations required for answering questions and creating practical recommendations.

Together, the tools allow the system to combine document-grounded financial guidance with numerical analysis.

## Conversational Memory

The application uses a LangGraph checkpointer with `InMemorySaver`.

Conversation state is associated with a `thread_id`, allowing related questions to retain context within the same conversation.

For example:

```text
User: My monthly income is 3000 USD and my expenses are 2200 USD.

User: Based on the information I gave you earlier, how much could I save?
```

The second request can use information from the previous interaction when it is executed within the same thread.

The project also maintains separate financial profiles for different users during the running session.

## Human-in-the-Loop

Before a recommendation is finalized, the workflow pauses for human review.

The reviewer can:

- **Approve** – accept the recommendation and continue the workflow.
- **Revise** – provide feedback and send the response back to the Advisor Agent for improvement.
- **Reject** – stop the corresponding action.

This demonstrates LangGraph's interrupt and resume capabilities using human feedback as part of the workflow.

## Main Entry Point

The application provides a main entry function:

```python
run_consultant(
    question,
    user_id,
    thread_id,
    reviewer=None
)
```

The function:

1. Accepts the user's request.
2. Executes the LangGraph workflow.
3. Handles Human-in-the-Loop interruptions.
4. Collects the review decision.
5. Resumes the graph when necessary.
6. Returns the final response as text.

## Demonstrations

The notebook contains multiple demonstrations covering the main project requirements, including:

- PDF-based RAG retrieval
- Financial calculations
- Collaboration between the Research and Advisor agents
- Profile updates
- Human approval
- Feedback-driven revision
- Rejection
- Follow-up questions using conversation memory
- Separate user profiles

The final verification confirms that the application state and conversation history behave as expected.

## Technologies

- Python
- Google Colab
- LangChain
- LangGraph
- OpenAI
- Chroma
- Hugging Face Embeddings
- Pydantic

## Running the Project

1. Open `Personal_Finance_Consultant_en.ipynb` in Google Colab.
2. Add the required OpenAI API key to **Colab Secrets**.
3. Upload the included CFPB PDF document when required by the notebook.
4. Run the notebook cells from top to bottom.
5. Execute the demonstration section to test the complete multi-agent workflow.

All required Python dependencies are installed by the pip installation commands at the beginning of the notebook.

## Security

API keys are not stored directly in the notebook.

Sensitive credentials are loaded from Google Colab Secrets/environment variables.

User identifiers in this project are used for educational demonstration and session-level profile separation. The implementation does not provide production-grade authentication or authorization and should not be treated as a production multi-user security model.

## Project Structure

```text
personal-finance-consultant-langgraph/
│
├── Personal_Finance_Consultant_en.ipynb
├── cfpb_your-money-your-goals_financial-empowerment_toolkit.pdf
└── README.md
```

## Project Status

**Completed**

The final notebook demonstrates:

- working RAG retrieval;
- multiple cooperating AI agents;
- successful use of multiple tools;
- LangGraph conversational memory;
- Human-in-the-Loop approval, revision, and rejection;
- financial profile management;
- multiple conversation threads and user separation.

The final notebook verification completes successfully.

## Disclaimer

This project is intended for **educational purposes only**.

The generated responses should not be considered professional financial advice.

## Author

**Anna Petrova ÖZGÜR**

Individual Project – **AI Agents & Integrations for Developers**
