# 🚀 Generative AI – Complete Learning Journey & Hands-on Implementations

Welcome to my **Generative AI Learning Repository!**

This repository documents my structured learning journey in Generative AI, Large Language Models (LLMs), Prompt Engineering, LangChain, Retrieval-Augmented Generation (RAG), AI Agents, and real-world AI applications.

My approach is focused on understanding concepts from fundamentals to advanced implementations through Python programming, hands-on experiments, practical examples, and projects.

This repository will be continuously updated as I learn and implement new concepts.

---

# 🎯 Learning Objectives

- Understand Generative AI and Large Language Models.
- Learn Prompt Engineering techniques and strategies.
- Integrate different LLMs into Python applications.
- Master LangChain and its ecosystem.
- Understand every stage of Retrieval-Augmented Generation (RAG).
- Work with document processing, text preprocessing, and embeddings.
- Implement vector databases and semantic search.
- Build basic and advanced RAG applications.
- Understand AI Agents, tools, and agentic workflows.
- Explore Model Context Protocol (MCP).
- Build, evaluate, and deploy real-world Generative AI applications.

---

# 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| LLM Providers | Google Gemini, Ollama |
| LLM Models | Gemini models, Qwen 2.5:3B |
| LLM Framework | LangChain |
| Prompt Engineering | Prompt Templates, Few-Shot, Chain of Thought |
| Document Processing | TextLoader, PDF Loaders |
| Text Processing | Regex, NLTK, spaCy |
| Machine Learning | NumPy, Pandas, Scikit-learn |
| Embeddings | Sentence Transformers, Hugging Face |
| Vector Databases | FAISS, ChromaDB, Pinecone |
| API Development | FastAPI |
| Development | VS Code, Jupyter Notebook |
| Version Control | Git and GitHub |

---

# 📚 Complete Generative AI Learning Roadmap

## 01. Generative AI Fundamentals

- What is Artificial Intelligence?
- AI vs Machine Learning vs Deep Learning.
- What is Generative AI?
- Discriminative AI vs Generative AI.
- Types of Generative AI.
- Applications of Generative AI.
- What are Large Language Models (LLMs)?
- How do LLMs work?
- Transformer Architecture.
- Encoder, Decoder, and Encoder-Decoder architectures.
- Self-Attention and Multi-Head Attention.
- Tokens and Tokenization.
- Context Window.
- Parameters and Weights.
- Temperature and Sampling.
- Hallucinations and limitations of LLMs.
- Pre-training, Fine-tuning, and Inference.

## 02. Large Language Model Integration

### LLM Fundamentals
- Understanding LLM providers.
- Cloud-based vs Local LLMs.
- Model selection and comparison.
- API keys and environment variables.
- LLM parameters and configurations.

### Gemini Integration
- Google Gemini API integration.
- Connecting Gemini with Python.
- Sending prompts to Gemini.
- Generating responses.
- Handling API errors.
- Building a basic Gemini chatbot.
- Maintaining conversation history.

### Ollama Integration
- Introduction to Ollama.
- Installing and running local models.
- Downloading and managing LLMs.
- Integrating Ollama with Python.
- Working with Qwen 2.5:3B.
- Generating responses using local LLMs.
- Building a local LLM chatbot.

### Practical Implementations
- Basic LLM applications.
- Question-answering applications.
- Chatbot development.
- Conversation management.
- Comparing cloud and local LLMs.

## 03. Prompt Engineering

### Prompt Engineering Fundamentals
- What is Prompt Engineering?
- Importance of effective prompting.
- Anatomy of a prompt.
- System, User, and Assistant messages.
- Instructions, context, input, and output.
- Zero-shot prompting.
- One-shot prompting.
- Few-shot prompting.

### Advanced Prompting Techniques
- Role-based prompting.
- Instruction-based prompting.
- Contextual prompting.
- Chain-of-Thought prompting.
- Step-back prompting.
- Self-consistency prompting.
- ReAct prompting.
- Structured output prompting.
- Constraint-based prompting.
- Multi-turn conversational prompting.
- Prompt chaining.
- Prompt decomposition.
- Negative prompting.
- Iterative prompt refinement.

### Prompt Optimization
- Writing clear and specific prompts.
- Controlling response length and format.
- Reducing hallucinations.
- Providing context and examples.
- Prompt testing and evaluation.
- Comparing different prompt strategies.
- Creating reusable prompt templates.

### Practical Implementations
- Text summarization.
- Question answering.
- Information extraction.
- Text classification.
- Content generation.
- Structured JSON generation.
- Conversational chatbots.

## 04. LangChain Framework

### LangChain Fundamentals
- Introduction to LangChain.
- LangChain architecture.
- LangChain ecosystem.
- Models and integrations.
- Chat models.
- LLM interfaces.
- Messages and message types.

### Prompt Templates
- PromptTemplate.
- ChatPromptTemplate.
- SystemMessagePromptTemplate.
- HumanMessagePromptTemplate.
- AI messages.
- FewShotPromptTemplate.
- FewShotChatMessagePromptTemplate.
- Partial prompt templates.
- Dynamic prompt variables.

### Output Parsers
- StrOutputParser.
- JSON output parsing.
- Structured output.
- Pydantic output parser.
- Output validation.
- Handling parsing errors.

### Chains and Runnables
- Introduction to chains.
- Sequential workflows.
- LCEL (LangChain Expression Language).
- RunnableSequence.
- RunnableParallel.
- RunnablePassthrough.
- RunnableLambda.
- RunnableBranch.
- Composing reusable chains.

### Conversation Memory and History
- Conversation history.
- ChatMessageHistory.
- Message management.
- Conversation summarization.
- Managing long conversations.
- Context management.
- Current LangChain message-history patterns.

### LangChain Tools and Integrations
- Model integrations.
- Document loaders.
- Text splitters.
- Embedding models.
- Vector stores.
- Retrievers.
- Tools and tool calling.

### LangChain Practical Projects
- LLM chatbot.
- Prompt-based application.
- Text summarization chain.
- Question-answering chain.
- Structured output application.
- Multi-step LLM workflow.

## 05. Retrieval-Augmented Generation (RAG)

### A. RAG Fundamentals

- What is RAG?
- Why do we need RAG?
- Problems with traditional LLMs.
- Knowledge cutoff and hallucinations.
- RAG architecture.
- RAG vs Fine-tuning.
- RAG vs Traditional LLM applications.
- Advantages and limitations of RAG.
- Basic RAG workflow.
- Naive RAG, Advanced RAG, and Modular RAG.

### B. Document Loading and Data Ingestion

Understand how external knowledge is collected and loaded into a RAG application.

- Introduction to document loading.
- LangChain Document Loaders.
- TextLoader.
- PyPDFLoader.
- PyMuPDFLoader.
- DirectoryLoader.
- CSVLoader.
- JSONLoader.
- WebBaseLoader.
- Unstructured document loading.
- Loading multiple documents.
- Document metadata.
- Page content and metadata.
- Handling encoding issues.
- Handling different document formats.

**Practical implementations:**
- Loading TXT files.
- Loading PDF files.
- Loading multiple documents.
- Extracting document content.
- Inspecting document metadata.

### C. Text Cleaning

Prepare raw documents before further processing.

- Lowercase conversion.
- Removing extra whitespaces.
- Removing newline and tab characters.
- Removing special characters.
- Removing HTML tags.
- Removing URLs.
- Removing email addresses.
- Removing unwanted symbols.
- Removing emojis when required.
- Expanding contractions.
- Removing duplicate sentences.
- Removing duplicate documents.
- Handling empty documents.
- Handling null values.
- Cleaning noisy text.

**Tools:** Python, Regex, TextBlob, contractions, emoji.

### D. Text Normalization

Standardize text to improve downstream processing.

**Tokenization**
- Sentence tokenization.
- Word tokenization.
- NLTK tokenization.
- spaCy tokenization.

**Stemming**
- What is stemming?
- Porter Stemmer.
- Snowball Stemmer.
- Lancaster Stemmer.
- Stemming using NLTK.
- Understanding stemming limitations.

**Lemmatization**
- What is lemmatization?
- Lemmatization vs Stemming.
- WordNet Lemmatizer.
- POS-based lemmatization.
- Lemmatization using NLTK.
- Lemmatization using spaCy.

**Additional preprocessing**
- Stopword removal.
- Part-of-speech tagging.
- Named Entity Recognition.
- Text normalization comparison.
- When to use and avoid normalization in semantic RAG pipelines.

### E. Document Chunking and Splitting

Divide large documents into smaller meaningful pieces.

- Why is chunking required?
- Document splitting.
- CharacterTextSplitter.
- RecursiveCharacterTextSplitter.
- TokenTextSplitter.
- MarkdownHeaderTextSplitter.
- HTMLHeaderTextSplitter.
- Code splitting.
- Semantic chunking.
- Fixed-size chunking.
- Sentence-based chunking.
- Chunk size.
- Chunk overlap.
- Metadata preservation.
- Parent-child chunking.
- Context-aware chunking.
- Comparing different chunking strategies.

### F. Embeddings

Convert text into numerical vector representations.

- What are embeddings?
- Why are embeddings important?
- Word embeddings vs Sentence embeddings.
- Dense embeddings.
- Sparse embeddings.
- Semantic representation.
- Embedding dimensions.
- Cosine similarity.
- Euclidean distance.
- Dot product.
- Similarity measurement.
- Embedding models.
- Hugging Face embeddings.
- Sentence Transformers.
- Google embedding models.
- Creating document embeddings.
- Creating query embeddings.
- Embedding model comparison.

### G. Vector Databases and Vector Stores

Store and search document embeddings efficiently.

- What is a vector database?
- Vector databases vs Traditional databases.
- Vector indexing.
- Similarity search.
- Metadata filtering.
- Storing document vectors.
- Retrieving relevant documents.

**Vector database technologies:**
- FAISS.
- ChromaDB.
- Pinecone.
- Weaviate.
- Qdrant.
- Milvus.

**Practical implementations:**
- Creating vector stores.
- Adding documents.
- Saving and loading indexes.
- Performing similarity searches.
- Filtering using metadata.
- Updating and deleting documents.

### H. Retrieval Mechanisms

Retrieve relevant information based on user queries.

- What is a retriever?
- Similarity Search Retriever.
- Similarity Score Threshold Retriever.
- Maximum Marginal Relevance (MMR).
- Top-K retrieval.
- Metadata filtering.
- Multi-query retrieval.
- Query expansion.
- Query transformation.
- Contextual compression.
- Hybrid search.
- Dense retrieval.
- Sparse retrieval.
- BM25 retrieval.
- Ensemble retrieval.

### I. RAG Generation Pipeline

Generate answers using retrieved information.

- Accepting user queries.
- Query preprocessing.
- Query embedding generation.
- Retrieving relevant document chunks.
- Ranking retrieved documents.
- Re-ranking.
- Context assembly.
- Constructing RAG prompts.
- Passing context to LLMs.
- Generating context-aware responses.
- Handling irrelevant context.
- Returning source documents.
- Source citations.
- Handling questions outside the knowledge base.
- Reducing hallucinations.

### J. Complete RAG Application

Build an end-to-end RAG application.

1. Collect documents.
2. Load documents.
3. Extract text.
4. Clean the text.
5. Normalize the text when appropriate.
6. Split documents into chunks.
7. Preserve document metadata.
8. Generate embeddings.
9. Store embeddings in a vector database.
10. Accept user queries.
11. Convert queries into embeddings.
12. Retrieve relevant chunks.
13. Re-rank retrieved results when needed.
14. Construct the context.
15. Create the final prompt.
16. Pass context and prompt to the LLM.
17. Generate the answer.
18. Return the answer with sources.
19. Evaluate the response.

### K. Advanced RAG

- Naive RAG.
- Advanced RAG.
- Modular RAG.
- Hybrid Search.
- Query Rewriting.
- Multi-Query Retrieval.
- HyDE (Hypothetical Document Embeddings).
- Contextual Retrieval.
- Re-ranking models.
- Parent Document Retriever.
- Self-Query Retriever.
- Multi-vector retrieval.
- Knowledge Graph RAG.
- Graph-based retrieval.
- Corrective RAG (CRAG).
- Self-RAG.
- Agentic RAG.
- Adaptive RAG.
- Multimodal RAG.
- Long-context RAG.
- RAG optimization.

### L. RAG Evaluation and Optimization

- Retrieval accuracy.
- Context relevance.
- Answer relevance.
- Faithfulness.
- Groundedness.
- Precision and Recall.
- Mean Reciprocal Rank (MRR).
- Normalized Discounted Cumulative Gain (NDCG).
- Retrieval latency.
- Generation latency.
- Chunk-size optimization.
- Chunk-overlap optimization.
- Embedding model comparison.
- Retrieval parameter tuning.
- RAG evaluation using Ragas.
- LLM-based evaluation.
- Testing hallucinations.

## 06. AI Agents and Agentic AI

### Fundamentals
- What are AI Agents?
- Traditional LLM applications vs AI Agents.
- Agent architecture.
- Agent reasoning and decision-making.
- Agent planning.
- Autonomous workflows.
- Tool calling.
- Function calling.

### LangChain Agents
- Agent fundamentals.
- Tools.
- Tool descriptions.
- Tool execution.
- ReAct agents.
- AgentExecutor concepts.
- Structured tool calling.
- Multi-tool workflows.
- Agent error handling.

### Advanced Agent Frameworks
- LangGraph fundamentals.
- Nodes and edges.
- State management.
- Conditional routing.
- Cyclic workflows.
- Checkpointing.
- Human-in-the-loop.
- Multi-agent systems.
- Agent collaboration.

### Practical Agent Projects
- Web search agent.
- Calculator agent.
- Document assistant.
- Research assistant.
- SQL database agent.
- Personal productivity agent.
- Multi-agent research workflow.

## 07. Model Context Protocol (MCP)

- What is MCP?
- Why MCP is required.
- MCP architecture.
- Host, Client, and Server.
- MCP communication.
- MCP tools.
- MCP resources.
- MCP prompts.
- Creating MCP servers.
- Connecting MCP clients.
- Integrating MCP with AI applications.
- Tool discovery and execution.
- MCP security and permissions.
- Building practical MCP applications.

## 08. Fine-Tuning and Model Customization

- What is fine-tuning?
- Pre-training vs Fine-tuning.
- Fine-tuning vs RAG.
- Supervised Fine-Tuning (SFT).
- Instruction tuning.
- Dataset preparation.
- Data formatting.
- Training and validation datasets.
- Transfer learning.
- Parameter-Efficient Fine-Tuning (PEFT).
- LoRA.
- QLoRA.
- Hugging Face Transformers.
- Fine-tuning evaluation.
- Model deployment.

## 09. Multimodal Generative AI

- Introduction to multimodal AI.
- Text generation.
- Image understanding.
- Image generation.
- Speech recognition.
- Text-to-speech.
- Audio understanding.
- Video understanding.
- Vision-language models.
- Multimodal LLMs.
- Multimodal embeddings.
- Multimodal RAG.
- Document and image question answering.

## 10. Generative AI Application Development

- Designing LLM-powered applications.
- FastAPI integration.
- Backend development.
- Connecting frontend and backend.
- React-based AI interfaces.
- Streaming LLM responses.
- Conversation history.
- User authentication.
- Database integration.
- File uploads.
- PDF question-answering.
- Chatbot development.
- Deployment and hosting.

## 11. Evaluation, Security and Production

- LLM evaluation.
- Prompt evaluation.
- RAG evaluation.
- Agent evaluation.
- Hallucination detection.
- Prompt injection.
- Data privacy.
- Secure API key management.
- Input validation.
- Output validation.
- Rate limiting.
- Logging and monitoring.
- Tracing.
- Latency optimization.
- Token usage and cost optimization.
- Production deployment.
- Version control and documentation.

---

# 🧪 Practical Projects Roadmap

The following projects will help transform theoretical knowledge into practical skills.

| Level | Project |
|---|---|
| Beginner | Gemini Chatbot |
| Beginner | Local Ollama Chatbot |
| Beginner | Prompt Engineering Playground |
| Beginner | Text Summarization Application |
| Intermediate | PDF Question Answering |
| Intermediate | Document-based RAG Chatbot |
| Intermediate | Multi-document RAG System |
| Intermediate | Semantic Search Application |
| Intermediate | Research Assistant |
| Advanced | Advanced RAG Application |
| Advanced | Agentic RAG System |
| Advanced | AI Research Agent |
| Advanced | MCP-powered AI Assistant |
| Advanced | Multimodal RAG Application |
| Advanced | Production-ready GenAI Application |

---

# 📂 Repository Structure

```text
GenAI-Learning/
│
├── README.md
│
├── LLM/
│   ├── Gemini LLM Integration/
│   │   └── chatbot implementation
│   │
│   └── Ollama LLM Integration/
│       └── local chatbot implementation
│
├── RAG/
│   │
│   ├── 01-document_loading/
│   │
│   ├── 02-text_cleaning/
│   │
│   ├── 03-text_normalization/
│   │   ├── tokenization/
│   │   ├── stemming/
│   │   └── lemmatization/
│   │
│   ├── 04-document_chunking/
│   │
│   ├── 05-embeddings/
│   │
│   ├── 06-vector_databases/
│   │
│   ├── 07-retrieval/
│   │
│   ├── 08-rag_generation/
│   │
│   ├── 09-advanced_rag/
│   │
│   └── 10-rag_evaluation/
│
├── Prompt-Engineering/
│
├── LangChain/
│
├── AI-Agents/
│
├── MCP/
│
├── Fine-Tuning/
│
├── Multimodal-GenAI/
│
├── GenAI-Projects/
│
└── .gitignore
```

*The structure above is the planned learning organization. Additional folders will be created as implementations are completed.*

---

# 📈 Learning Progress Tracker

| Topic | Status |
|---|---|
| LLM Integration | Practiced |
| Gemini Chatbot | Practiced |
| Ollama Chatbot | Practiced |
| RAG Fundamentals | Learned |
| Document Loading | Practiced |
| Text Cleaning | Practiced |
| Stemming | In Progress |
| Lemmatization | In Progress |
| Prompt Engineering | Planned |
| LangChain Advanced Concepts | Planned |
| Document Chunking | Planned |
| Embeddings | Planned |
| Vector Databases | Planned |
| Retrieval Mechanisms | Planned |
| Complete RAG Application | Planned |
| Advanced RAG | Planned |
| AI Agents | Planned |
| MCP | Planned |
| Fine-Tuning | Planned |
| Multimodal GenAI | Planned |
| Deployment | Planned |

---

# 📅 Daily Learning Methodology

I follow a practical learning process:

1. Understand the concept and its purpose.
2. Learn the underlying theory.
3. Understand the architecture and workflow.
4. Implement the concept using Python.
5. Experiment with different examples and datasets.
6. Test the implementation.
7. Document the learning.
8. Commit and push the daily progress to GitHub.

Each implementation is maintained separately wherever practical to make learning, testing, and revision easier.

---

# 🎯 My Long-Term Goal

My goal is to become a skilled **Generative AI Developer** with strong practical knowledge of:

- Python Programming.
- Large Language Models.
- Prompt Engineering.
- LangChain.
- Retrieval-Augmented Generation.
- Vector Databases and Embeddings.
- AI Agents and Agentic Workflows.
- Model Context Protocol.
- Fine-Tuning and Multimodal AI.
- Real-world AI Application Development.

This repository represents my continuous learning, hands-on practice, experimentation, and growth in Generative AI.

---

## 👨‍💻 Connect With Me

**GitHub:** [harshavardhandoma22-spec](https://github.com/harshavardhandoma22-spec)

---

⭐ Feel free to explore my implementations and follow my learning journey.

**Learn → Understand → Implement → Experiment → Build → Improve.**

🚀 Learning Generative AI one implementation at a time!
