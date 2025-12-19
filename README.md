💬 AI Chat Assistant using Streamlit & Google Gemini
📌 Project Description

This project is a conversational AI web application built using Streamlit, LangChain, and Google Gemini.
It allows users to interact with an AI assistant in a chat-style interface, maintaining conversation context and memory across messages.

The assistant responds like an expert in all domains, making it suitable for general Q&A, learning, and experimentation with LLM-powered chat systems.

✨ Key Features

💬 Chat-style UI using Streamlit

🧠 Conversation memory management

🔁 Context-aware responses

🤖 Powered by Google Gemini (gemini-2.5-pro)

🔐 Secure API key handling using .env

♻️ Conversation reset using bye

🧩 Clean and minimal code structure

🧠 How It Works

User enters a message via chat input

Message is stored in session memory

Full conversation history is sent to Gemini

AI generates a contextual response

Response is displayed in chat format

Typing bye clears the conversation and memory

🛠️ Technologies Used

Python

Streamlit – Web UI

LangChain

Google Gemini API

python-dotenv

Session State for memory handling

📂 Project Structure
project/
│
├── app.py               # Streamlit chat application
├── .env                 # API key storage
├── requirements.txt     # Dependencies
└── README.md

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo

2️⃣ Install Dependencies
pip install streamlit langchain langchain-google-genai python-dotenv

3️⃣ Configure Environment Variables

Create a .env file:

gak=YOUR_GOOGLE_GEMINI_API_KEY

▶️ Run the Application
streamlit run app.py

🧪 Usage

Type your message in the chat input

The AI responds with expert-level answers

Conversation context is preserved

Type bye to reset the chat

🚧 Limitations

Requires internet connection

No persistent database (session-based memory only)

Single-user session

🔮 Future Enhancements

Persistent chat history (database)

User authentication

Role-based assistants

Streaming responses

UI theming & chat export

👤 Author

Sangem Shiva Ram
Aspiring Data Analyst & Agentic AI Developer

⭐ Why This Project Matters

This project demonstrates:

Practical LLM integration

Context-aware chat memory

Real-world Streamlit applications

Foundations of Agentic AI systems

A solid base for building advanced AI assistants.
