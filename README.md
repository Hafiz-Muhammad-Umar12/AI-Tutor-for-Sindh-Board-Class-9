# AI Tutor - Personalized Learning Assistant

AI Tutor is a comprehensive, AI-powered educational platform designed to provide personalized learning experiences. By leveraging Retrieval-Augmented Generation (RAG) and advanced LLM agents, it helps students interact with their study materials, generate custom quizzes, and receive intelligent tutoring tailored to their progress.

## 🚀 Key Features

- **Intelligent Chat (RAG):** Upload textbooks and notes to chat with your documents using context-aware AI.
- **Personalized Quizzes:** Automatically generate quizzes from your study material to test your knowledge.
- **AI Tutors:** Specialized agents for different subjects and exam preparation.
- **Progress Tracking:** Monitor your learning journey with detailed analytics.
- **Fine-tuned Models:** Backend support for custom-trained models optimized for educational content.
- **Multi-format Support:** Handle PDFs, books, and various document types efficiently.

## 🛠️ Tech Stack

### Backend
- **Framework:** [FastAPI](https://fastapi.tiangolo.com/) (Python 3.10+)
- **Database:** PostgreSQL (via SQLAlchemy & Alembic)
- **Vector Store:** Qdrant (for RAG and semantic search)
- **AI/ML:** LangChain/LlamaIndex, OpenAI/Anthropic APIs, Hugging Face Transformers
- **Task Queue:** Celery/Redis (Planned)

### Frontend
- **Framework:** React / Next.js (TypeScript)
- **Styling:** Tailwind CSS

### Infrastructure
- **Containerization:** Docker & Docker Compose
- **Version Control:** Git

## 📂 Project Structure

```text
ai-tutor/
├── backend/            # FastAPI Application logic
│   ├── app/            # Core application code
│   │   ├── ai/         # LLM agents, memory, and finetuning
│   │   ├── api/        # REST API routes and dependencies
│   │   ├── rag/        # RAG pipeline and vector store clients
│   │   └── ...
│   ├── datasets/       # Data for training and evaluation
│   ├── uploads/        # User-uploaded books and notes
│   └── tests/          # Unit and integration tests
├── frontend/           # React/Next.js web application
├── docker/             # Docker configuration files
├── docs/               # Technical documentation
└── ...
```

## ⚙️ Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+
- Docker & Docker Compose
- PostgreSQL & Qdrant (or use Docker)

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your API keys and database credentials
   ```
5. Run migrations:
   ```bash
   alembic upgrade head
   ```
6. Start the development server:
   ```bash
   uvicorn app.main:app --reload
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## 🐳 Docker Deployment
You can run the entire stack using Docker Compose:
```bash
docker-compose up --build
```

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
Built with ❤️ for better learning.
