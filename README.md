# AI-Powered Semantic Search Engine

An AI-based e-commerce search system that delivers fast, relevant, and personalized product results. It improves traditional keyword search by using vector-based semantic matching and real-time personalization, so users find what they mean — even with typos or vague queries.

---

## What It Does

- **Semantic Search:** Finds products based on meaning using vector embeddings for similarity matching, not just keyword overlap.
- **Fast Autosuggest:** Instantly suggests products, categories, and search phrases using Elasticsearch.
- **Personalized Results:** Learns from each user's clicks and preferences via Redis to adjust rankings in real time.
- **Reranking Engine:** A cross-encoder model refines initial results for higher precision and relevance.
- **Microservice Architecture:** Decoupled services (React frontend, Node.js API gateway, Python ML service) for scalability.

---

## How It Works

1. The React frontend sends the user's query to the Node.js API Gateway.
2. The API routes it to the Python Search Service, which runs a vector search in ChromaDB to find semantically related products.
3. A reranker model scores and sorts the most relevant results.
4. Redis boosts personalized results based on user history.
5. MongoDB and Elasticsearch handle structured product data and autosuggestions.

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React + Material-UI | User interface |
| Gateway | Node.js (Express) | API routing and orchestration |
| Search Service | Python (FastAPI) | Vector search and reranking |
| Vector Store | ChromaDB | Stores embeddings for semantic retrieval |
| Primary Database | MongoDB | Product and category storage |
| Caching | Redis | Personalization and fast lookups |
| Autosuggest | Elasticsearch | Prefix and keyword-based suggestions |
