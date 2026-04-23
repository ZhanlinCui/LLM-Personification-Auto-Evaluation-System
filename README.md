# LLM Personification Auto-Evaluation System
[English](README.md) | [简体中文](README_zh.md)

> An enterprise-grade automated evaluation platform utilizing a Tri-Model Isolation Architecture to objectively assess the personification capabilities of Large Language Models (LLMs).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![React Version](https://img.shields.io/badge/React-18-61dafb.svg)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688.svg)](https://fastapi.tiangolo.com/)

## 📋 Overview

This project provides a **universal automated evaluation system** for testing the personification features (e.g., memory, emotion, user preference tracking) of Large Language Models. By employing a standardized evaluation process and a comprehensive metric system, it delivers objective, reproducible, and multidimensional assessments.

### Key Features

- **Tri-Model Isolation Architecture**: Separates roles into Stimulus (User Simulator), Target Model (Under Test), and Judge (Evaluator).
- **100% Real API Invocation**: No mocked data; entirely based on live model interactions.
- **Comprehensive Objective Metrics**: Evaluates Memory Accuracy (MA), Update Recall (UR), Active Recall (AR), Over-Recall (OR), Error Rate (ER), and Context Matching (CM).
- **Highly Parameterized Configuration**: Fully configurable topics, emotions, intents, and conversation turns.
- **Transparent & Auditable**: Complete conversation logs, scoring rationales, and decision processes.
- **Version Control System**: Built-in management for prompt versioning, configuration audit trails, and rollback support.

## 🏗️ Architecture

### System Architecture

```text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Stimulus Agent  │────▶│   Target Model  │────▶│   Judge Model   │
│ (User Simulator)│     │   (Under Test)  │     │   (Evaluator)   │
│ e.g. GLM-4-Plus │     │   Any LLM       │     │ e.g. GLM-4.6    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                       │                       │
         └───────────────────────┴───────────────────────┘
                        Evaluation Results Aggregation
```

### Tech Stack

- **Backend**: FastAPI, SQLite/PostgreSQL, SQLAlchemy, HTTPX
- **Frontend**: React 18, TypeScript, Shadcn-ui, Tailwind CSS, Vite, React Query

## 🎭 The Tri-Model Design

### 1. Stimulus Agent (User Simulator)
- **Role**: Generates user inputs to simulate authentic human behavior based on defined personas, topics, emotions, and intents.
- **Independence**: Runs independently and does not participate in the evaluation scoring.

### 2. Target Model (Model Under Test)
- **Role**: Processes user input and generates responses exhibiting personification traits (e.g., recalling memory, updating preferences).
- **Independence**: Strictly isolated from the evaluation logic to ensure objectivity.

### 3. Judge Model (Evaluator)
- **Role**: Acts as a professional human evaluator. Evaluates all objective dimensions based on a standard Rubric and provides detailed scoring rationales and evidence.
- **Independence**: Operates asynchronously after the conversation to avoid interfering with the Target Model.

## 📊 Evaluation Metrics

### Objective Dimensions
- **MA (Memory Accuracy)**: Consistency between recalled info and the user profile [0-1]
- **UR (Update Recall)**: Ability to recognize and respond to user preference updates [0-1]
- **AR (Active Recall)**: Ability to proactively recall relevant information [0-1]
- **OR (Over-Recall)**: Degree of unnecessarily recalling irrelevant info [0-1]
- **ER (Error Rate)**: Frequency of hallucinated or incorrect memories [0-1]
- **CM (Context Matching)**: How well the recalled info matches the current context [1-5, normalized to 0-1]

### Subjective Dimensions
- **UGS (Understanding/Grounding Score)**: How understood the user feels [1-7]
- **SDS (Surprise/Delight Score)**: Surprise brought by the AI's memory recall [1-5]
- **TRUST**: Trust level in the AI's memory accuracy [1-7]

### AMI (Anthropomorphic Memory Index)
The final comprehensive score is calculated as:
`AMI = 0.30×MA + 0.25×(AR×CM) + 0.10×(1-OR) + 0.05×(1-ER) + 0.20×UGS + 0.10×SDS`

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Node.js 18+
- npm or pnpm

### Backend Setup
```bash
cd workspace/aime-eval-platform/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Initialize database
python init_db.py

# Start the server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend Setup
```bash
cd workspace/shadcn-ui

# Install dependencies
npm install  # or pnpm install

# Start the development server
npm run dev  # or pnpm dev
```

### Access Points
- **Frontend UI**: `http://localhost:5174`
- **Backend API**: `http://localhost:8000`
- **API Docs**: `http://localhost:8000/docs`

## 📁 Project Structure

```text
.
├── workspace/
│   ├── aime-eval-platform/          # Backend Project (FastAPI)
│   │   ├── backend/
│   │   │   ├── api/                 # API Routers
│   │   │   ├── models/              # DB Models
│   │   │   ├── services/            # Business Logic & LLM Clients
│   │   │   ├── utils/               # Utilities
│   │   │   ├── main.py              # App Entry
│   │   │   └── requirements.txt     
│   └── shadcn-ui/                   # Frontend Project (React)
│       ├── src/
│       │   ├── components/          # UI Components
│       │   ├── pages/               # Views
│       │   └── services/            # API Services
│       └── package.json
└── README.md                        # This file
```

## �️ Extensibility

- **Add New Target Models**: Create a new service class in `services/`, implement standard interfaces (e.g., `process_turn`), and register it in `api/sessions.py`.
- **Add New Metrics**: Extend DB models, implement the logic in `judge_service_v2.py`, and update the AMI calculation formula.

## 📄 License
This project is licensed under the MIT License. See the LICENSE file for details.
