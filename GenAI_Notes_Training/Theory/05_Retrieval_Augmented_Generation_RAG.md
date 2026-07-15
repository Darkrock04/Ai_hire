# 5. Retrieval-Augmented Generation (RAG)

Large Language Models (LLMs) suffer from two fundamental problems:
1.  **Stale Knowledge:** Their knowledge is frozen at the time their training ended.
2.  **Hallucination:** If they don't know a fact, they will confidently invent one.

**Retrieval-Augmented Generation (RAG)** solves both problems. It gives the LLM the ability to dynamically search an external database (like a company's internal PDFs, or live internet data) for factual information *before* generating an answer.

## 5.1 The Core RAG Workflow
RAG operates in two distinct phases: Indexing (Data Preparation) and Retrieval/Generation (User Interaction).

### Phase 1: Indexing (Preparing the Data)
Before a user can ask a question, the external knowledge base must be prepared.
1.  **Chunking:** Massive documents (like a 500-page PDF) are broken down into smaller, manageable chunks (e.g., 500 words per chunk). LLMs have context limits, so you cannot feed an entire book into the prompt.
2.  **Embedding:** Each chunk of text is passed through an Embedding Model (e.g., OpenAI's `text-embedding-ada-002`). This model converts the text into a massive dense vector of numbers (e.g., 1536 dimensions) that captures the *semantic meaning* of the text.
3.  **Vector Database:** These vectors (and the original text chunks they represent) are stored in a specialized Vector Database (like ChromaDB, FAISS, Pinecone, or Qdrant) designed for lightning-fast similarity searches.

### Phase 2: Retrieval and Generation (The User Interaction)
1.  **The Query:** The user asks a question: "What is our company's remote work policy?"
2.  **Query Embedding:** The user's question is passed through the *exact same* Embedding Model to convert it into a vector.
3.  **Semantic Search (Retrieval):** The Vector Database performs a mathematical search (usually Cosine Similarity) comparing the question's vector to all the document vectors. It retrieves the top $K$ most mathematically similar chunks (e.g., the 3 chunks that actually talk about remote work).
4.  **Prompt Augmentation:** The retrieved text chunks are injected into a massive prompt alongside the user's original question.
    *   *Prompt:* "Answer the user's question using ONLY the following context. \n\n Context: [Insert Retrieved Chunks Here] \n\n Question: What is our company's remote work policy?"
5.  **Generation:** The LLM reads the context, grounds its answer in the factual data, and generates a highly accurate, hallucination-free response.

## 5.2 Advanced RAG Techniques
Standard RAG often fails if the initial retrieval step grabs the wrong chunks of text. Advanced techniques focus on improving retrieval accuracy.

### 5.2.1 Query Expansion & Routing
*   **Query Expansion:** Users often write poor search queries. Before searching the database, an LLM rewrites the user's query into multiple, highly optimized search terms to cast a wider net.
*   **Query Routing:** An LLM acts as a traffic cop. If the user asks about an employee's salary, it routes the query to a SQL database. If the user asks about the employee handbook, it routes the query to the Vector Database.

### 5.2.2 Re-ranking
Standard Vector Databases use fast but relatively "dumb" math (Cosine Similarity) to retrieve the top 20 documents. 
*   **Re-ranking:** A separate, highly intelligent (but slower) Cross-Encoder model looks at those 20 documents and re-scores them based on deep contextual relevance to the query, bubbling the absolute best 3 documents to the very top to be fed to the LLM.

### 5.2.3 Chunking Strategies
*   **Naive Chunking:** Splitting text every 500 characters. Bad because it splits sentences in half.
*   **Recursive Character Text Splitting:** Tries to split on paragraphs, then sentences, keeping semantic ideas together.
*   **Semantic Chunking:** Uses embeddings to calculate when the topic of the text actually shifts, and draws chunk boundaries there.

## 5.3 Vector Databases vs. Graph Databases
While Vector Databases are the standard for RAG, they struggle with highly interconnected data (e.g., "Who is the CEO of the company that acquired the startup founded by John Doe?"). 
*   **GraphRAG:** Uses Knowledge Graphs (Neo4j) to map entities and their relationships. The LLM traverses the graph to answer complex, multi-hop reasoning questions that a standard vector search would fail at.
