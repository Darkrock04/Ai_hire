# 7. Agents and Tool Use

An LLM on its own is just a brain locked in a box. It can process text, but it cannot *do* anything. It cannot search the live internet, it cannot send an email, and it cannot run code.

**Agents** bridge this gap. An Autonomous Agent is a system where an LLM is given access to a suite of external tools and acts as the central reasoning engine, deciding *which* tools to use and *when* to use them to achieve a complex goal.

## 7.1 The Anatomy of an Agent
An Agent system consists of three main components:
1.  **The Core LLM:** The "brain." It analyzes the user's request, reasons about how to solve it, and plans a sequence of actions.
2.  **Memory:**
    *   *Short-term memory:* The context window (the ongoing chat history).
    *   *Long-term memory:* A Vector Database (RAG) that allows the agent to recall past interactions or factual knowledge across multiple sessions.
3.  **Tools (Actions):** External APIs and functions the agent is explicitly taught how to use. Examples include:
    *   Google Search API
    *   Python REPL (for writing and executing code to do math or data analysis)
    *   Calculator
    *   Email API (SendGrid)

## 7.2 How Agents Think: The ReAct Framework
To prevent the LLM from randomly guessing which tools to use, we structure its thought process using the **ReAct (Reasoning and Acting)** prompting framework.

ReAct forces the LLM to output a specific sequence of text before taking any action:
1.  **Thought:** The LLM reasons out loud about what it needs to do next based on the current situation.
2.  **Action:** The LLM outputs the exact name of the tool it wants to use.
3.  **Action Input:** The exact parameters it wants to pass to that tool.
4.  **Observation:** (This is provided by the external system). The tool runs, and the result is pasted back into the prompt for the LLM to read.

*   *The Loop:* The LLM repeats this Thought -> Action -> Observation loop continuously until its "Thought" determines that it has fully solved the user's original request, at which point it outputs the final answer.

## 7.3 Orchestration Frameworks
Building agentic loops from scratch requires a lot of complex string parsing and API management. Frameworks have emerged to standardize this process.

### 7.3.1 LangChain
The most popular framework for building LLM applications.
*   Provides standardized interfaces for connecting to hundreds of different LLMs, Vector Databases, and Tools.
*   **Chains:** Allows you to link multiple prompts and models together in a sequence.
*   **Agents:** Provides built-in ReAct implementations. You simply define the tools, provide the LLM, and LangChain handles the recursive loop and string parsing automatically.

### 7.3.2 LlamaIndex (formerly GPT Index)
While LangChain is a general-purpose framework, LlamaIndex focuses specifically on data ingestion, indexing, and RAG.
*   It excels at deeply complex data structures, allowing agents to route queries across multiple different RAG pipelines and SQL databases seamlessly.

## 7.4 Multi-Agent Systems
The cutting edge of Agent development is moving away from single "God Agents" trying to do everything, toward **Multi-Agent Systems** (using frameworks like AutoGen or CrewAI).

*   **The Concept:** You create a team of specialized, smaller agents. For example, to build a software application, you create:
    *   A "Project Manager Agent"
    *   A "Coder Agent"
    *   A "QA Tester Agent"
*   **The Workflow:** The agents converse with *each other* in a loop. The Manager delegates tasks, the Coder writes the code, the QA agent tests it and sends error logs back to the Coder for fixing. Human intervention can be requested if the agents get stuck.
