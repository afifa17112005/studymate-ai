# StudyMate AI - Memory-Powered AI Study Companion

An intelligent study assistant that remembers students' learning history using Hindsight AI memory and provides personalized guidance.

## Features

- 🧠 **Persistent Memory**: Remembers quiz performance, mistakes, and learning patterns
- 📚 **Personalized Study Plans**: Generates customized plans based on weak topics
- 🤖 **AI-Powered Tutor**: Provides instant guidance with memory context
- 📊 **Progress Tracking**: Visual dashboard with performance analytics
- ❓ **Practice Questions**: AI-generated questions for targeted practice

## Tech Stack

- **Backend**: FastAPI (Python)
- **Frontend**: Streamlit
- **AI/ML**: Groq/OpenAI/Ollama LLMs
- **Memory**: Hindsight AI
- **Database**: SQLite (with SQLAlchemy ORM)
- **Container**: Docker & Docker Compose

## Quick Start

### Option 1: Docker (Recommended)

```bash
# Clone the repository
git clone <repository-url>
cd studymate-ai

# Copy environment variables
cp backend/.env.example backend/.env
# Edit backend/.env with your API keys

# Start with Docker Compose
docker-compose up --build
