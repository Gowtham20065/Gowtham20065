# Hi, I'm Gowtham Boda 👋

Integrated M.Tech Software Engineering student at VIT-AP University (CGPA 8.55, graduating June 2027).  
Specializing in high-performance Backend Microservices, Distributed Systems, and Deterministic AI/RAG Pipelines.  
National Rank 132 / 85,000+ (99.85 percentile) in Naukri Campus Young Turks 2026 • Seeking a paid 6-month SDE / Backend / AI/ML internship.

---

### 🛠️ Core Technical Skills

- **Languages:** Python, TypeScript, JavaScript (ES6+), SQL
- **Backend & APIs:** FastAPI, Node.js / Express.js, RESTful APIs, Microservices Architecture, JWT Auth, Zod Validation, Distributed Rate Limiting (Redis + Lua), Next.js 16 (App Router), Flask
- **Databases & Caching:** PostgreSQL 16 (Prisma ORM 6.4), MongoDB, Redis 7 (Caching & Lua Scripting), SQLite, ChromaDB
- **Applied AI & RAG:** LangGraph (Cyclic State Machines), LlamaParse, Table-Aware RAG, Vector Embeddings (`bge-small-en-v1.5`), Groq (Llama 3.3), Google Gemini API, AST-Based Deterministic Math Sandbox, Chainlit, Pydantic, Scikit-learn
- **Security & Cryptography:** AEAD Ciphers (AES-256-GCM, ChaCha20-Poly1305), PBKDF2 (SHA-256, 200k iterations), PyCryptodome, Steganography & Steganalysis
- **DevOps, Tooling & Quality:** Docker & Docker Compose (Multi-stage), GitHub Actions CI/CD, Pytest, Jest, Git

---

### 🚀 Featured Projects

#### 1. [RealEstateHub — Scalable Distributed Microservices Platform](https://github.com/Gowtham20065/realestate-hub)
- Decoupled polyglot architecture: TypeScript/Express edge gateway & auth service + Python FastAPI recommendation engine using scikit-learn.
- Polyglot persistence: PostgreSQL 16 (Prisma ORM) for transactional entities and MongoDB for agent reviews.
- Distributed Redis 7 caching and atomic Lua token-bucket rate limiting (cold latency of 45–55 ms reduced to 5–10 ms on cache hits, >60% drop).
- Full React frontend dashboard with protected routes, search filters, inquiry tracking, and lead management.
- 15+ automated tests across Jest and Pytest with multi-stage Docker Compose orchestration.

#### 2. [Agentic DRHP Financial Extraction & AST Auditing Pipeline](https://github.com/Gowtham20065/agentic-drhp-analysis_updated)
- Autonomous table-aware RAG pipeline and LangGraph cyclic agent parsing 500+ page IPO prospectuses across 6 SEBI DRHPs.
- Zero arithmetic hallucinations: Replaced model math with an isolated Python AST evaluator (`ast.NodeVisitor`) that deterministically computes CAGR, EBITDA margins, and YoY growth.
- Dual-LLM support (Groq Llama 3.3 70B & Google Gemini) and zero-key local parsing fallback (`pypdf`) alongside LlamaParse.
- Page-level citation provenance (`[Source: filename.pdf, p. 142]`), Pydantic data extraction, and evaluation harness with Groundedness > 0.90.

#### 3. [Encrypted Multi-Carrier Steganography & Cryptanalysis Suite](https://github.com/Gowtham20065/Image-Steganography) • [Live Demo](https://image-steganography-lf7r.onrender.com)
- Multi-carrier data-hiding platform concealing authenticated encrypted payloads in PNG images and 16-bit PCM WAV audio.
- Authenticated AEAD encryption (AES-256-GCM & ChaCha20-Poly1305) with PBKDF2 key derivation and tamper detection alerts.
- Texture-adaptive spatial variance filter maintaining Chi-Square p > 0.95 (resisting detection where sequential LSB failed at p < 0.01).
- 58 automated Pytest test suite ensuring 100% data recovery fidelity and tamper detection; deployed live on Render.

---

### 📬 Connect With Me

- **Portfolio:** [gowtham20065.github.io/portfolio](https://gowtham20065.github.io/portfolio/)
- **LinkedIn:** [linkedin.com/in/gowtham-boda2005](https://www.linkedin.com/in/gowtham-boda2005)
- **GitHub:** [@Gowtham20065](https://github.com/Gowtham20065)
- **Email:** gowthamboda234@gmail.com
