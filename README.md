# AI-Powered Business Assistant (RAG)

An AI system that transforms static business websites into intelligent assistants using Retrieval-Augmented Generation (RAG).

## Overview

This project builds a system that:
- Extracts website content
- Converts it into embeddings
- Retrieves relevant context using FAISS
- Generates answers using an LLM

## Tech Stack

- Hugging Face (Phi-3, sentence-transformers)
- FAISS
- BeautifulSoup
- Python

## How It Works

Website → Chunking → Embeddings → FAISS → Retrieval → LLM → Answer

## Features

- Source citations  
- Confidence scoring  
- Multi-page reasoning  

## Example

Question: What services do you offer?

Answer:
- Garden renovations
- Patios
- Raised beds
- Fencing
- Maintenance

## Report

See https://drive.google.com/file/d/1SWnBHAZCuw9o6Doup9H7hampqvqiQGah/view?usp=sharing

## Demo

- Colab: https://colab.research.google.com/drive/1MFmy8T1PdtglTj-4H2S7Ul6W_8iAb5eL?usp=sharing  
- Video: https://drive.google.com/file/d/1j5DeARtWdQglFbl-eqz_XGCC0XJ_TFuP/view?usp=sharing
