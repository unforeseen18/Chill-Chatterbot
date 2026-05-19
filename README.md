# 🤖 Chill-Chatterbot

Chill-Chatterbot is an AI-powered conversational chatbot developed using Python and Deep Learning techniques. The chatbot is trained using an intent-based dataset containing user patterns, categories, and responses. It uses an LSTM (Long Short-Term Memory) neural network model to understand user messages and generate intelligent conversational responses.

The project demonstrates the practical implementation of Natural Language Processing (NLP), Deep Learning, and GUI-based chatbot interaction.

--------------------------------------------------

# 🚀 Features

- AI-powered chatbot
- Deep Learning based response generation
- Intent classification using LSTM
- NLP preprocessing using NLTK
- Interactive GUI chat interface
- Real-time conversation handling
- Trainable custom dataset
- Beginner-friendly architecture

--------------------------------------------------

# 🧠 Technologies Used

- Python
- TensorFlow
- Keras
- NLTK
- Pickle
- Tkinter GUI
- Deep Learning (LSTM)

--------------------------------------------------

# 📂 Project Structure

Chill-Chatterbot/
│
├── intents.json
├── train_chatbot.py
├── chatgui.py
├── chatbot_model.h5
├── words.pkl
├── classes.pkl
├── README.md
└── requirements.txt

--------------------------------------------------

# ⚙️ Installation & Setup

## Step 1: Clone Repository

git clone https://github.com/unforeseen18/Chill-Chatterbot.git

--------------------------------------------------

## Step 2: Open Project Folder

cd Chill-Chatterbot

--------------------------------------------------

## Step 3: Create Virtual Environment (Recommended)

### Windows

python -m venv venv
venv\Scripts\activate

### Linux/Mac

python3 -m venv venv
source venv/bin/activate

--------------------------------------------------

## Step 4: Install Required Modules

pip install tensorflow keras nltk pickle-mixin numpy

Or install directly using requirements file:

pip install -r requirements.txt

--------------------------------------------------

# 🏋️ Train the Chatbot Model

Run the training script:

python train_chatbot.py

After successful execution, the following files will be generated:

- chatbot_model.h5
- words.pkl
- classes.pkl

--------------------------------------------------

# 💬 Run the Chatbot

Execute the GUI chatbot:

python chatgui.py

The chatbot window will open and you can start chatting with the AI assistant.

--------------------------------------------------

# 🌐 How to Host the Chatbot Online

The chatbot can be hosted online using Flask + Render.

--------------------------------------------------

# ✅ Step 1: Install Flask & Gunicorn

pip install flask gunicorn

--------------------------------------------------

# ✅ Step 2: Create Flask Application

Create a file named:

app.py

Example Flask setup:

from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return "Chill-Chatterbot is Live!"

if __name__ == "__main__":
    app.run()

--------------------------------------------------

# ✅ Step 3: Create requirements.txt

pip freeze > requirements.txt

--------------------------------------------------

# ✅ Step 4: Create Procfile

Create a file named:

Procfile

Add:

web: gunicorn app:app

--------------------------------------------------

# ✅ Step 5: Push Project to GitHub

git init
git add .
git commit -m "Initial Commit"
git branch -M main
git remote add origin https://github.com/unforeseen18/Chill-Chatterbot.git
git push -u origin main

--------------------------------------------------

# ✅ Step 6: Deploy Using Render

1. Open Render:
https://render.com

2. Login using GitHub

3. Click:
New → Web Service

4. Select repository:
Chill-Chatterbot

5. Configure:

- Runtime: Python

- Build Command:
pip install -r requirements.txt

- Start Command:
gunicorn app:app

6. Click Deploy

--------------------------------------------------

# 🌍 Live Deployment

After deployment, Render generates a live URL like:

https://chill-chatterbot.onrender.com

Your chatbot is now accessible online.

--------------------------------------------------

# 📈 Future Enhancements

- Voice-enabled chatbot
- OpenAI/GPT integration
- User authentication system
- Chat history storage
- Multi-language support
- Sentiment analysis
- Web-based modern UI
- Database integration
- Java Spring Boot backend integration

--------------------------------------------------

# 🧩 AI Workflow

User Message
      ↓
NLP Preprocessing
      ↓
Intent Classification (LSTM)
      ↓
Response Prediction
      ↓
Random Response Selection
      ↓
Chatbot Reply

--------------------------------------------------

# ❗ Error Guide

If you encounter errors related to Keras compatibility:

pip uninstall keras
pip install keras==2.2.0

--------------------------------------------------

# 🧑‍💻 Author

Prajakta Chhetri

GitHub Repository:

https://github.com/unforeseen18/Chill-Chatterbot

--------------------------------------------------

# 📜 License

This project is developed for educational and academic purposes. It can be used for learning Artificial Intelligence, NLP, Deep Learning, and chatbot development concepts.

