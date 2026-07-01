# YouTube Transcript Agent

An AI-powered agent that extracts YouTube video transcripts and allows users to interact with the content using Natural Language Processing.

## Features

- Extract transcripts from YouTube videos
- Process and clean transcript text
- Ask questions about video content
- Summarize videos automatically
- RAG-based retrieval system

## Tech Stack

- Python
- Jupyter Notebook
- LangChain
- YouTube Transcript API
- OpenAI / LLMs
- FAISS

## Workflow

1. Input YouTube URL
2. Fetch Transcript
3. Preprocess Text
4. Create Embeddings
5. Store in Vector DB
6. Query Using Natural Language

## Installation

```bash
git clone https://github.com/1246aman/youtube-transcript-agent.git

cd youtube-transcript-agent

pip install -r requirements.txt