# Smart Health Agent 

A comprehensive application that uses multi agent workflow to get real-time health metrics, weather, and Retrieval Augmented Generation (RAG) that can process multimodal documents to provide personalized health recommendations, powered by Gemma 3 on Ollama and LangGraph.


## Overview

This repository demonstrates a complete workflow for health data analysis and personalized recommendations:

1. **Health data integration**: Analyze health metrics from synthetic data  or Google Fit API.
2. **Document processing**: Extract information from health-related documents (PDFs)
3. **Weather integration**: Incorporate local weather data for context-aware recommendations
4. **Personalized guidance**: Generate health recommendations based on all available data

The implementation leverages Ollama for powerful RAG-enhanced conversational AI capabilities and LangGraph for agent orchestration.

## Features

- **Multimodal Processing**: Extract and analyze text, tables, images, and charts from health documents
- **Intelligent Document Analysis**: Automatically detects and processes charts/graphs with specialized description
- **Personalized Recommendations**: Combines health metrics with document knowledge
- **Interactive Chat Interface**: Ask follow-up questions about your health data and received recommendations
- **Weather Integration**: Incorporates local weather data for context-aware health recommendations
- **Agent-Based Architecture**: Uses LangGraph for orchestrated agent workflows

## System Architecture

The Smart Health Agent operates through a team of specialized AI agents working together:

1. **Health Metrics Analyst Agent**: Examines fitness data, vitals, and activity levels
2. **Environmental Context Agent**: Evaluates local weather to customize recommendations
3. **Medical Knowledge Agent**: Processes medical records to find relevant health insights
4. **Personalized Recommendation Agent**: Combines all insights to create a tailored health plan

All agents communicate through a LangGraph orchestration system running on Cloud Run.


## Using the Application

1. In the UI:
   - Select data source (Synthetic Data or Google Fit (Deprecated))
   - Enter your city name for weather data
   - Provide a folder path containing medical PDF documents
   - Click "Activate Agent System" 
   - Interact with the Smart Health Agent Chat to ask health-related questions

2. The application will:
   - Process your health data
   - Analyze weather conditions
   - Index your health documents for RAG
   - Generate personalized health recommendations
   - Allow follow-up questions via chat


## Requirements

- Python 3.10+
- Ollama installed and running (see [Ollama Setup](#ollama-setup) section)
- Google Fit API access (optional, see [Google Fitness API Setup](#google-fitness-api-setup))
- Required Python packages (see requirements.txt)

## Model Details

The application uses:
- **Ollama**: For LLM capabilities and text generation
- **LangGraph**: For agent orchestration and workflow management
- **Sentence Transformers**: For document embeddings
- **FAISS**: For vector database storage

## Required APIs and Dependencies

- Ollama (for LLM capabilities)
- Open-Meteo (for weather data)
- Google Fit API (optional, for health data)
- PyMuPDF (for PDF processing)
- FAISS (for vector database)
- LangGraph (for agent orchestration)
