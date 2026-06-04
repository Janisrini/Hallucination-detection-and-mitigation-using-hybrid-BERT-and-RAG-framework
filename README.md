# Hallucination-detection-and-mitigation-using-hybrid-BERT-and-RAG-framework
HDM is an advanced AI chatbot application with an integrated Hallucination Detection and Mitigation system. Unlike standard chatbots, HDM automatically verifies every sentence of its own responses before displaying them to the user. Factually incorrect sentences are highlighted in red and users can click them to see exactly what was wrong and the corrected version inline.


The application has two modes — a Chat Mode that works like ChatGPT with real-time hallucination checking, and an Analyzer Mode where users can paste any text to get a detailed sentence-level factual analysis with confidence scores.


Built with a React.js frontend, Python FastAPI backend, and powered by Meta's LLaMA 3.3 70B model via Groq API. The project is based on a published research paper on hybrid BERT-RAG frameworks for LLM reliability, benchmarked at 91.7% detection accuracy and 76% reduction in hallucination rate on the TruthfulQA dataset.
