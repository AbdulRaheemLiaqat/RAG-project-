# Assignment 4 — RAG Short Report

## Document

The supplied document is a 10-page scanned handwritten AI assignment. It contains probability calculations, a perceptron example, and a forward/backward propagation example.

## Approach

I used a code-based RAG pipeline with LangChain. Because the PDF is scanned, OCR is performed first. The extracted text is split into overlapping chunks. Each chunk is converted into an embedding using `all-MiniLM-L6-v2`, and the embeddings are stored in a FAISS vector index. For each question, the most relevant chunks are retrieved and supplied to Gemini as context.

## Five document questions

1. **Q1(a):** What is the result for `P(B=good, F=empty, G=empty, S=yes)`?  
   **Source result:** `0.0288`.

2. **Q1(b):** What is the result for `P(B=bad, F=empty, G=not empty, S=no)`?  
   **Source result:** `0.002`.

3. **Q1(c):** What is `P(S=yes | B=bad)`?  
   **Source result:** `0.08`.

4. **Q2:** What are the learning rate and final learned weights?  
   **Source result:** learning rate `η=1`; final learned weights `(0, 0, 1)`.

5. **Q3:** What are the hidden-layer outputs and output-layer predictions after forward propagation?  
   **Source result:** `h1≈0.6273`, `h2≈0.6285`, `o1≈0.7314`, `o2≈0.7412`.

## Hallucination check

An additional question asks for the student's GPA and university email address. Those details are not established by the assignment content used for the RAG answers. A correctly grounded response should say that the information was not found rather than inventing values.

## RAG vs. a plain prompt

A plain prompt does not automatically provide the model with the private document. Therefore, for questions that depend on exact equations, values, or results from the assignment, the model may guess or rely on unrelated training knowledge.

RAG improves grounding by retrieving the relevant document chunks before generation. This makes the answer more tied to the supplied source and provides page metadata for verification.

The main weakness in this project is OCR quality. Since the source is handwritten, mathematical symbols and numbers can sometimes be misread. For that reason, retrieved answers should be checked against the original scanned page when exact numerical accuracy matters.

## Conclusion

The project demonstrates how RAG connects an LLM to a private document. Instead of asking the model to remember the assignment, the system retrieves the relevant content at question time and uses it as context. This reduces unsupported answers and makes document-specific question answering more reliable.
