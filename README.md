# 🍽️ Restaurant Chatbot

A rule-based chatbot for a restaurant built with Python and Flask. Handles common customer queries like menu, deals, reservations, timings, delivery, and location through a real-time chat interface.

\---

## ✨ Features

* **10+ intents** — menu, deals, reservations, timings, location, delivery, prices, contact, greetings, and more
* **Quick-reply buttons** — clickable suggestion chips for common queries
* **Urdu language support** — understands greetings like salam, shukriya, khuda hafiz
* **Real-time chat UI** — no page reload, async fetch-based messaging
* **Clean interface** — responsive chat window with user and bot bubbles

\---

## 🛠️ Tech Stack

* **Python** — core logic and intent matching
* **Flask** — web framework and REST API
* **HTML / CSS / JavaScript** — frontend chat interface

\---

## 📁 Project Structure

```
restaurant-chatbot/
│
├── app.py              ← Flask server, intent matching logic, and chat route
├── requirements.txt    ← Python dependencies
├── README.md
│
└── templates/
    └── index.html      ← Chat UI frontend
```

\---

## 🚀 Setup \& Run

### 1\. Clone the repository

```bash
git clone https://github.com/shahzaib0123/restaurant-chatbot.git
cd restaurant-chatbot
```

### 2\. Install dependencies

```bash
pip install -r requirements.txt
```

### 3\. Run the app

```bash
python app.py
```

### 4\. Open in browser

Visit: **http://127.0.0.1:5000**

\---

## 💬 Supported Intents

|What you type|Bot responds with|
|-|-|
|menu, food, eat|Full menu with prices|
|deals, offer, discount|Today's special deals|
|reserve, book, table|Reservation contact info|
|hours, timing, open|Opening hours|
|location, address, where|Restaurant address|
|order, delivery, home|Delivery info and charges|
|price, cost, rate|Price ranges by category|
|contact, phone, call|Contact details|
|hi, hello, salam|Welcome greeting|
|thanks, shukriya|Farewell message|
|bye, khuda hafiz|Goodbye message|

\---

## 🔌 API Routes

|Route|Method|Description|
|-|-|-|
|`/`|GET|Serves the chat interface|
|`/chat`|POST|Accepts a message, returns a bot reply as JSON|

### Example API request

```json
POST /chat
{ "message": "What is on the menu?" }
```

### Example response

```json
{ "reply": "Our menu includes:\\n🍕 Pizza - Rs. 800\\n🍔 Burger - Rs. 400 ..." }
```

\---

## 📦 Requirements

* Python 3.8+
* Flask

