# Ghada Bezine

**Engineering student at MedTech, Tunisia | AI, Data and Cybersecurity**

I design and evaluate applied AI systems, with a focus on LLM agents, retrieval-augmented generation and deep learning for security. My projects are tested, measured against baselines and documented with their limitations.

**Currently seeking a final-year graduation internship (PFE) in AI, data or cybersecurity.**
Contact: [LinkedIn](https://www.linkedin.com/in/bezine-ghada/)

## Selected projects

### [BrakeGuard](https://github.com/ghadabezine/brakeguard) | Deep learning for automotive cybersecurity
Intrusion detection for vehicle CAN networks. A compact PyTorch model (120K parameters) classifies attacks and identifies the malicious messages.
- 0.92 AUROC in locating malicious messages on an unseen drive, compared with 0.70 without message-level supervision
- Benchmarked against seven models across five experiments
- Interactive demo and 43 automated tests

*PyTorch, scikit-learn, Gradio*

### [The Operator](https://github.com/saloua-ch/the-operator) | Human-approved AI agent
Agent that finds job openings, tailors application documents and applies only after user approval.
- 87.5% task success across 40 evaluation scenarios, at $0.006 per task
- No harmful action in any of 10 prompt-injection tests
- **My contribution (team of three):** browser automation on real job sites, LangSmith tracing, model fallback and the evaluation run

*Python, FastAPI, browser-use, LangSmith, Docker*

### [Al-Murshid](https://github.com/ghadabezine/The-Librarian) | Multilingual legal question answering
Retrieval-augmented assistant for Tunisian personal status law, answering in Arabic, French and English with citations to the official texts.
- Correct article retrieved in the top five results for 97.5% of 203 test questions
- Corpus of 260 pages of official legislation
- **My contribution (team of three):** OCR, article parsing, chunking, embeddings, hybrid search and reranking

*Python, FastAPI, React, BM25, e5-large*

### [Secure AI Chatbot](https://github.com/ghadabezine/secure-ai-chatbot) | LLM application security
Company chatbot that answers from internal documents according to each user's clearance level.
- Filters documents by clearance and blocks known prompt-injection and data-extraction patterns in English and French
- Role-based access, audit log and attack simulator
- **My contribution (team of two):** RAG pipeline, security layer, PostgreSQL persistence, evaluation and attack simulator

*Python, FastAPI, ChromaDB, PostgreSQL, React*

### [Kounouz Al Najeh](https://github.com/ghadabezine/kounouz-al-najeh) | Full-stack learning platform
Student mobile app and admin dashboard for courses, files, notes and quizzes.
- Generates multiple-choice quizzes from uploaded course PDFs with GPT-4
- REST API with file storage in MongoDB GridFS
- **My contribution (team project):** API and database, file uploads, AI quiz generation and chat, notes and streaks

*Node.js, Express, MongoDB, React, React Native, Flask*

## Technical skills

| Area | Tools |
|---|---|
| AI and machine learning | PyTorch, scikit-learn, RAG, LLM agents, LangSmith |
| Backend and data | Python, FastAPI, Node.js, PostgreSQL, MongoDB |
| Frontend and deployment | React, React Native, Docker |
