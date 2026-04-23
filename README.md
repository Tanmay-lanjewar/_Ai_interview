# 🎯 AI Interview Simulation Platform

A full-stack web application that simulates real interview experiences by combining dynamic question generation, voice-based responses, and intelligent feedback analysis. The platform helps users practice technical interviews in an interactive and structured environment.

---

## 🚀 Features

* 🎤 **Voice-Based Interaction**
  Users can answer interview questions using speech, which is converted to text in real-time.

* 💬 **Dynamic Question Flow**
  Generates interview questions based on selected technology stack (e.g., MERN, Node.js, Java).

* 🧠 **Intelligent Feedback System**
  Provides structured feedback including:

  * Score
  * Strengths
  * Areas for improvement

* 🔄 **Context-Aware Conversations**
  Maintains interaction flow across multiple questions for a more realistic experience.

* 📊 **Performance Insights**
  Tracks responses and provides meaningful evaluation of user performance.

---

## 🏗️ Tech Stack

### Frontend

* **React.js**
* **TypeScript**
* **Tailwind CSS**
* **React Speech Recognition**
* **React Webcam**

### Backend

* **Node.js**
* **Express.js**
* **MongoDB**

### AI Integration

* **LLM (Gemini API)** for:

  * Question generation
  * Answer evaluation

---

## 📁 Project Structure

```bash
project-root/
│
├── frontend/              # React application
│   ├── components/
│   ├── pages/
│   └── services/
│
├── backend/               # Express server
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── services/
│
└── README.md
```

---

## 🔌 API Endpoints

### Generate Question

```http
POST /api/generate-question
```

### Evaluate Answer

```http
POST /api/evaluate-answer
```

### (Optional) Fetch Questions (Fallback)

```http
GET /api/questions?techStack=mern
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ai-interview-platform.git
cd ai-interview-platform
```

---

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_uri
GEMINI_API_KEY=your_api_key
```

Start backend:

```bash
npm start
```

---

### 3. Setup Frontend

```bash
cd frontend
npm install
npm start
```

---

## 💡 How It Works

1. User selects a technology stack
2. System generates a question dynamically
3. User answers using voice or text
4. Answer is processed and evaluated
5. Feedback is displayed
6. Next question is generated based on interaction

---

## 🎯 Use Cases

* Interview preparation for developers
* Practice technical and behavioral questions
* Improve communication and problem-solving skills

---

## 🚀 Future Improvements

* Resume-based question generation
* Adaptive difficulty levels
* Detailed analytics dashboard
* Multi-language support
