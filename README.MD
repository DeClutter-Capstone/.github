# DeClutter - AI Interior Design Transformation

DeClutter is an AI-powered interior design application that transforms room images into different aesthetic styles using AI image generation.

Upload a room photo and instantly visualize redesigned versions of your space.

---

## Features

- AI-powered room transformations
- Multiple interior design styles
- Image upload support
- Transformation history
- FastAPI backend
- React frontend

---

## Supported Styles

- Minimalist
- Modern
- Scandinavian
- Bohemian
- Industrial
- Rustic
- Spa

---

## Supported Room Types

- Bedroom
- Living Room
- Kitchen
- Bathroom

---

## Tech Stack

### Backend
- FastAPI
- SQLModel
- PostgreSQL

### Frontend
- React
- TypeScript
- Tailwind CSS
- Vite

### AI
- OpenAI GPT Image 2
- Replicate

---

## Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/DeClutter.git
cd DeClutter
```

### Backend Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Run Backend

```bash
uvicorn app.main:app --reload
```

Backend runs on:

```text
http://localhost:8000
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

## API Documentation

FastAPI automatically generates API documentation:

```text
http://localhost:8000/docs
```

---

## Team

- Mohamed Elfaki
- Firas Nazar
- Saad Ahmed
- Ahmed Salmi

Eastern Mediterranean University  
CMSE 405/406 Graduation Project

---

## License

Academic project for educational purposes.
