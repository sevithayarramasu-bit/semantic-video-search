# Semantic Video Search Engine

## YouTube Q&A Assistant

A YouTube Video Question Answering system that allows users to ask questions about YouTube videos and receive answers based on their transcripts.

This project uses Retrieval-Augmented Generation (RAG) to find relevant information from video transcripts and generate context-aware answers using a Large Language Model.

## Features

- Extracts transcripts from YouTube videos.
- Splits transcripts into smaller text chunks.
- Converts text into numerical embeddings using Sentence Transformers.
- Uses FAISS for semantic similarity search.
- Retrieves relevant transcript sections based on user questions.
- Generates answers using the Hugging Face Inference API and Llama 3.1.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| YouTube Transcript API | Transcript extraction |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| Hugging Face API | Language model integration |
| Llama 3.1 | Answer generation |
| NumPy | Numerical operations |
| Google Colab | Development environment |

## How It Works

1. The user provides a YouTube video URL.
2. The system extracts the video's transcript.
3. The transcript is divided into smaller text chunks.
4. Sentence Transformers converts the chunks into embeddings.
5. FAISS stores the embeddings for efficient similarity search.
6. The user's question is also converted into an embedding.
7. FAISS retrieves the most relevant transcript sections.
8. The retrieved context is passed to Llama 3.1 through the Hugging Face API.
9. The model generates an answer based on the retrieved information.

## Project Structure

```text
Semantic-Video-Search-Engine/
|
|-- sevi_YouTube_QA_Assistant_Colab.ipynb
|-- README.md
```

## Getting Started

### 1. Open the Notebook

Open the file `sevi_YouTube_QA_Assistant_Colab.ipynb` using Google Colab.

### 2. Install Dependencies

Run the installation cell provided in the notebook.

### 3. Configure Hugging Face API

Set up your Hugging Face access token before running the model.

Never upload your actual API token to GitHub. Use Google Colab Secrets or environment variables to keep it private.

### 4. Run the Notebook

Execute the notebook cells, provide a YouTube video URL, and start asking questions about the video's content.

## Future Improvements

- Support searching across multiple YouTube videos.
- Retrieve relevant video timestamps along with answers.
- Develop an interactive web interface using Streamlit.
- Improve retrieval quality using advanced embedding models.
- Explore multimodal search using video frames and audio.

## Author

**Sevitha Yarramasu**

B.Tech Biological Sciences  
Indian Institute of Technology Madras

Interested in Artificial Intelligence, Machine Learning, Deep Learning, and building practical AI applications.
