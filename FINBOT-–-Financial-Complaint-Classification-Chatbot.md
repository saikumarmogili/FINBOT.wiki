FINBOT is a natural language processing (NLP)-based chatbot that classifies consumer financial complaints and provides contextually relevant responses using a structured knowledge base. Built as a prototype for enhancing customer service automation in financial services, FINBOT integrates semantic similarity techniques, traditional machine learning, and a user-friendly interface for seamless interaction.

 Project Objectives

Build a functional NLP chatbot capable of understanding financial complaints.

Classify complaints into product categories using a lightweight ML model.

Leverage BERT-based semantic similarity to match user input with historical complaints.

Deliver a relevant and human-like response drawn from a predefined knowledge base.

💪 Technical Approach

1. Data Preprocessing

Cleaned and tokenized complaint narratives.

Filtered incomplete records.

Combined low-frequency labels into broader categories to improve model performance.

2. Embedding Generation

Used Sentence-BERT to convert complaint narratives into 768-dimensional vectors.

Saved embeddings in .npy format for efficient loading and querying.

3. Classification Engine

Trained TF-IDF + Logistic Regression and SVM models on product/sub-product labels.

Used this initial classification to guide response retrieval.

4. Semantic Search

Calculated cosine similarity between user input and knowledge base embeddings.

Retrieved the most semantically similar complaint and mapped it to the appropriate response.

5. Frontend Interface

Developed using Streamlit for rapid prototyping and live demonstration.

Accepts free-text input from users.

Displays predicted category and relevant response in real-time.

🛋 Challenges & Mitigations

⚠️ Label Imbalance

Problem: Disproportionate representation of certain complaint categories.

Solution: Aggregated minor classes and used stratified sampling during training.

⚠️ Semantic Overlap

Problem: Similar narratives across distinct categories (e.g., billing issues in credit vs. mortgage).

Solution: Combined semantic search with hard classification boundaries.

⚠️ Performance Bottlenecks

Problem: High latency due to real-time BERT embedding computation.

Solution: Precomputed and cached embeddings in .npy format.

⚠️ Data Quality

Problem: Missing narratives and inconsistent product labels.

Solution: Cleaned nulls, standardized labels, and filtered low-quality entries.

✅ Key Outcomes

Developed a context-aware chatbot capable of interpreting nuanced financial complaints.

Achieved fast and relevant response generation using precomputed BERT embeddings.

Delivered an interactive Streamlit app for end-to-end demonstration.


