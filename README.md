🗨️ Django Chat App
A simple real-time chat application built with Django.
It allows users to create or join chat rooms, send messages, and fetch messages dynamically.

🚀 Features
Create or join chat rooms by name.

Send and receive messages in real time.

Messages stored in the database for persistence.

JSON API endpoint for fetching messages (useful for AJAX or frontend frameworks).

📂 Project Structure
Code
chat-app/
│
├── chat/
│   ├── models.py        # Database models (Room, Message)
│   ├── views.py         # View functions (home, room, checkview, send, getMessages)
│   ├── urls.py          # URL routing
│   └── templates/
│       ├── home.html    # Homepage (enter room + username)
│       └── room.html    # Chat room interface
│
├── manage.py
└── requirements.txt
⚙️ Setup Instructions
Clone the repository

bash
git clone https://github.com/yourusername/chat-app.git
cd chat-app
Create a virtual environment

bash
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows
Install dependencies

bash
pip install -r requirements.txt
Run migrations

bash
python manage.py migrate
Start the server

bash
python manage.py runserver
Open your browser at:
👉 http://127.0.0.1:8000/

🛠 Models
Room
name → unique name of the chat room.

Message
value → the text of the message.

user → username of the sender.

room → foreign key to the Room.

🌐 URL Endpoints
URL Pattern	View Function	Purpose
/	home	Homepage with room join form
/<room>/	room	Enter a specific chat room
/checkview	checkview	Create or join a room
/send	send	Send a message (POST)
/getMessages/<room>/	getMessages	Fetch messages for a room (JSON)


🔄 Typical Flow
User visits / → enters username + room name.

Form submits to /checkview → room is created or joined.

Redirects to /<room>/?username=John.

Inside the room:

/send → sends messages.

/getMessages/<room>/ → fetches messages for live updates.

📌 Notes
This app uses AJAX polling for fetching messages.

For true real-time chat, you can extend it with Django Channels (WebSockets).

🧑‍💻 Author: UGONO AKPEVWEOGHENE
Built with ❤️ using Django.
