# news-engine
📰 News Engine

A real-time, personalized News Intelligence Platform that aggregates
news from multiple sources, filters content based on user interests,
triggers relevance-based alerts, and provides an AI-powered
conversational interface over the collected news.

🚀 Project Overview

News Engine is designed to turn large volumes of incoming news into
personalized and actionable information.

The platform:

Aggregates news from RSS feeds, public APIs, and permitted web
sources

Removes duplicate news and categorizes incoming content

Extracts entities such as companies, people, and topics

Generates embeddings for semantic search and AI-powered interaction

Matches incoming news with user-defined interests

Calculates relevance scores and triggers alerts for high-relevance
events

Provides an AI chat interface for asking questions about the news
corpus

Provides dashboards for users and news agencies

Performs trend and engagement analytics

✨ Key Features

1. Automated News Ingestion

A scheduled ingestion process collects news periodically from multiple
sources.

Processing pipeline:

News Sources → Ingestion → De-duplication → Categorization → Entity Extraction → Embeddings

The project document specifies an hourly scheduled cron job for the MVP.

2. Personalized Trigger Engine

The trigger engine is the core personalization component.

It:

Reads user interests such as keywords, categories, and entities

Matches incoming news against user profiles

Applies relevance scoring

Triggers an event when the relevance threshold is met

Sends an alert through the configured notification channel

Supported outputs include:

Email alerts

In-app notifications

3. AI News Chat

The platform includes an AI chat layer that allows users to interact
conversationally with the collected news.

Example queries:

"What's happening in AI funding this week?"

"Summarize Tesla news in the last 24 hours."

The AI layer uses Retrieval-Augmented Generation (RAG) with vector
search and an LLM to provide contextual responses.

4. User Dashboard

The user dashboard provides visibility into:

Collected news

News counts and trends

Recent triggered alerts

Chat history

Top categories

5. Agency Dashboard

The agency dashboard provides analytics such as:

Total users

Category distribution

Most active user interests

Trigger analytics

6. Analytics Engine

The analytics component supports:

Per-user insights

Per-agency insights

Trend detection over time

🏗️ Architecture

                    ┌─────────────────────┐
                    │   News Sources      │
                    │ RSS / Public APIs   │
                    │ Permitted Scraping  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Ingestion Layer    │
                    │ De-duplication      │
                    │ Categorization       │
                    │ Entity Extraction    │
                    │ Embeddings           │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
        ┌─────────────────┐        ┌──────────────────┐
        │ Trigger Engine  │        │   Vector Search  │
        │ Interest Match  │        │   ChromaDB       │
        │ Relevance Score │        └────────┬─────────┘
        │ Alert Trigger   │                 │
        └────────┬────────┘                 ▼
                 │                 ┌──────────────────┐
                 ▼                 │    RAG + LLM     │
        ┌─────────────────┐        │    AI Chat       │
        │ Email / In-App  │        └────────┬─────────┘
        │ Notifications   │                 │
        └─────────────────┘                 │
                                            ▼
                                  ┌──────────────────┐
                                  │ User / Agency    │
                                  │ Dashboards       │
                                  └──────────────────┘

🛠️ Tech Stack

Component               Technology

Backend                 Flask
Primary Database        Amazon DynamoDB
Vector Database         ChromaDB
AI / LLM                Gemini AI / Local LLM
AI Architecture         RAG
Vector Search           ChromaDB
Background Processing   Cron + Background Worker
Language                Python
Frontend                Minimal web interface

🗄️ Data Model

The project uses a multi-tenant data model with the following logical
entities:

Tenants

Stores agency information.

tenant_id
name
created_at

Users

user_id
tenant_id
email
name
password
created_at

Interests

Stores user-specific news preferences.

interest_id
user_id
keywords
categories

News Items

Stores processed news content.

news_id
title
content
source
published_at
category
embedding_id

Triggers

Stores relevance-triggered events.

trigger_id
user_id
news_id
score
sent
created_at

Chat History

Stores interactions with the AI news assistant.

chat_id
user_id
query
response
created_at

🔄 Core Workflow

News Processing

1. Fetch news
      ↓
2. Remove duplicates
      ↓
3. Categorize content
      ↓
4. Extract entities
      ↓
5. Generate embeddings
      ↓
6. Store news + embeddings

Personalized Alerts

Incoming News
      ↓
Compare with User Interests
      ↓
Calculate Relevance Score
      ↓
Threshold Met?
   ↙         ↘
 Yes          No
  ↓            ↓
Trigger       Ignore
Alert

AI Question Answering

User Question
      ↓
Query Embedding
      ↓
Vector Search
      ↓
Retrieve Relevant News
      ↓
RAG Context
      ↓
LLM
      ↓
Contextual Answer

📊 Project Complexity

The project combines several components into a single platform:

Automated data ingestion

Data cleaning and de-duplication

News categorization

Entity extraction

Semantic embeddings

Vector search

Personalized relevance scoring

Event/alert triggering

RAG-based question answering

LLM integration

Multi-tenant data modeling

User and agency analytics

This makes the project a practical combination of backend engineering,
data processing, artificial intelligence, NLP, and information
retrieval.

🎯 Project Objectives

The main objectives are to:

Reduce the effort required to monitor large volumes of news

Deliver information based on individual user interests

Identify high-relevance events automatically

Enable conversational access to the news corpus

Provide useful analytics for users and news agencies

🔮 Future Scope

Potential future improvements include:

More news-source integrations

Improved relevance-ranking models

Advanced trend detection

More notification channels

Improved personalization using user feedback

More sophisticated RAG pipelines

Enhanced analytics and visualization

Scalable background processing for larger news volumes

👨‍💻 Project Highlights

Project: News Engine
Domain: AI / NLP / News Intelligence / Backend Development
Backend: Flask
Database: DynamoDB
Vector Database: ChromaDB
AI: RAG + LLM
Language: Python
