# Legal-Document-Retrieval-and-Analysis-using-RAG
This project focuses on building an intelligent Retrieval-Augmented Generation (RAG) system for legal document understanding and question answering.
The dataset comprises diverse legal texts such as non-disclosure agreements, merger contracts, and privacy policies, enabling the model to retrieve, contextualize, and generate accurate legal insights.

The objective is to streamline legal research and document review by providing quick, precise responses to complex queries through dynamic retrieval from a structured legal corpus.

#Goal

Automate legal information retrieval for faster document analysis.

Improve research accuracy through contextualized generative responses.

Support informed decision-making for legal professionals and departments.

#Key Concepts

Legal NLP & Document Intelligence

Retrieval-Augmented Generation (RAG) for contextual responses

Vector Database for semantic search and retrieval

Domain-specific document processing and clause identification

#Dataset Structure

contractnli/ – Non-disclosure & confidentiality agreements

cuad/ – Contracts annotated with legal clauses

maud/ – Merger and acquisition agreements

privacy_qa/ – Privacy policy QA dataset

Each dataset is accompanied by benchmark JSON files (contractnli.json, cuad.json, maud.json, privacy_qa.json) containing evaluation questions and answers.

#Tech Stack

Language: Python

Frameworks/Libraries: LangChain, FAISS/ChromaDB, OpenAI API, Pandas

Components: Data Preparation • Vector DB Setup • RAG Chain Implementation
