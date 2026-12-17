# 🧠 Mental Health ChatBot

A friendly chatbot built using **Flask**, **HTML/CSS**, **JavaScript**, and **Web Speech API** that supports mental wellness by answering common emotional concerns using voice and text.

![WhatsApp Image 2025-07-29 at 21 52 48_b2222644](https://github.com/user-attachments/assets/6e6dd753-1af9-4725-aa41-5f8dfb46667c)
![WhatsApp Image 2025-07-29 at 21 53 01_20b8f417](https://github.com/user-attachments/assets/93d48b1c-268d-42b7-9cb3-b079d4ccc95c)

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

### Architecture diagram

```mermaid
flowchart LR
    U["User"] -->|text| UI["Chat UI<br/>HTML · CSS · JS"]
    U -->|voice| STT["Web Speech API<br/>speech recognition"]
    STT --> UI
    UI -->|message| APP["Flask app (app.py)"]
    APP --> BL["bot_logic.py<br/>keyword rules → response sets"]
    BL --> APP --> UI
    UI --> TTS["Web Speech API<br/>speech synthesis"]
```

### Basic workflow

1. The user types or speaks how they feel (for example "I'm stressed").
2. The browser turns speech into text with the **Web Speech API**.
3. Flask passes the message to `bot_logic.py`, which looks for keywords such as stress, panic, sad, tired or happy.
4. The bot replies with a matching coping tip, breathing or grounding exercise, or a positive quote.
5. The reply is shown and read aloud.

### Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Voice | Web Speech API (recognition and synthesis) |

### Algorithms

| Technique | Purpose |
|---|---|
| **Keyword-based intent matching** | Detects the user's mood or request |
| **Random choice from response sets** | Varies replies within each mood |

No machine-learning model is used. This bot is for support only and is not a replacement for professional help.
<!-- ARCH-OVERVIEW:END -->

## 🛠 Tech Stack
- Python Flask (Backend)
- HTML, CSS, JavaScript (Frontend)
- Web Speech API (Voice Input/Output)
- Render (Deployment)

## ✨ Features
- 💬 Chat with mental health responses
- 🎤 Voice input using browser mic
- 🔊 Bot reads answers aloud
- 💡 Creative responses for emotions like sadness, stress, boredom, motivation
- 💻 Stylish glassmorphic UI

## 🧪 How to Run Locally

```bash
git clone https://github.com/your-username/mental-health-chatbot.git
cd mental-health-chatbot
pip install Flask
python app.py

