# Fine-tuned Chatbot Tim Legal berbasis RAG

Submission Dicoding pengembangan sistem Q&A hukum indonesia dengan pendekatan Retrieval-Augmented-Generation (RAG).

## 🤖 Model & Dataset
- Model: Gemma4-E2B-it (instruct) [Huggingface](unsloth/gemma-4-E2B-it)
- Dataset Fine-Tuned: [Alpaca GPT4 Indonesian](https://huggingface.co/datasets/Ichsan2895/alpaca-gpt4-indonesian)
- Fine-Tuned model: [dzuladj/Gemma4-E2B-fine-tuned-alpaca](https://huggingface.co/dzuladj/Gemma4-E2B-fine-tuned-alpaca)
- GRPO model: [dzuladj/gemma4-grpo-merged-alpaca](https://huggingface.co/dzuladj/gemma4-grpo-merged-alpaca)

## 🚀 Improvement (Roadmap)

**RAG Architecture & Extraction:**
- [ ] Replace PyMuPDF with Docling for Markdown-aware parsing.
- [ ] Implement Hierarchical Chunking (Bab -> Bagian -> Pasal) to preserve legal context.
- [ ] Fix and stabilize the Advanced RAG Pipeline (HyDE + Cross-Encoder Reranking).

**Model Optimization:**
- [ ] Enable Native Thinking mode during the fine-tuning/GRPO process.
- [ ] Tune parameter constraints (`repetition_penalty`, `temperature`) for legal document reading.

**System & Deployment:**
- [ ] Wrap the LCEL pipeline into a REST API using FastAPI.
- [ ] Containerize the application using Docker & Docker Compose.
- [ ] Migrate Vector Store to PostgreSQL (pgvector) for robust production scale.
- [ ] Build an interactive UI (Streamlit/Gradio) with real-time response streaming.
- [ ] Integrate RAGAS/TruLens metrics to evaluate Faithfulness and Answer Relevance.
