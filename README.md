# Real-Time Chat Application

Built a real-time chat app with FastAPI and WebSockets. This was a team project where I handled the backend - WebSocket connections, JWT auth, and the database schema.

## Features

Real-time messaging with WebSockets, user authentication, multiple chat rooms, message history, typing indicators, and online user tracking. Pretty standard chat app stuff but it works well.

## Tech Stack

Backend: FastAPI, WebSockets, SQLAlchemy, JWT, BCrypt  
Frontend: Vanilla JavaScript (kept it simple)  
Database: SQLite for dev, PostgreSQL ready for production  
Deployment: Docker, Render

## Quick Start

Install dependencies:
```bash
pip install -r requirements.txt
```

Run it:
```bash
python main.py
```

Open `index.html` in your browser or serve it:
```bash
python -m http.server 3000
```

Then register/login and start chatting.

## API Endpoints

Authentication:
- `POST /register` - Create account
- `POST /login` - Login
- `POST /logout` - Logout

Rooms:
- `GET /rooms` - List rooms
- `POST /rooms` - Create room
- `POST /rooms/{room_id}/join` - Join room
- `GET /rooms/{room_id}/messages` - Get messages

WebSocket:
- `WS /ws/{room_id}?token={jwt_token}` - Real-time messaging

## Database

Four main tables: Users, Rooms, Messages, and RoomMembers. Pretty straightforward schema - users can be in multiple rooms, messages belong to rooms, etc.

## Configuration

Set these environment variables if needed:
- `SECRET_KEY` - For JWT tokens
- `DATABASE_URL` - Database connection
- `ALLOWED_ORIGINS` - CORS settings

Defaults: Port 8001, SQLite database, 30 min JWT expiry.

## Deployment

Docker:
```bash
docker build -t realtime-chat .
docker run -p 8001:8001 realtime-chat
```

Or deploy to Render - it'll auto-detect the `render.yaml` file.

## Why I Built This

Wanted to learn WebSockets and real-time systems. This was good practice for connection management, async Python, and building something that actually works with multiple users.

## Future Ideas

File sharing, voice messages, message reactions, search functionality. Maybe video calls if I get ambitious.

## Performance

Tested with 100+ concurrent users, handles 1000+ messages per minute. Response time under 100ms for most endpoints.

## License

MIT - feel free to use it

---

Built for learning WebSockets and real-time systems
