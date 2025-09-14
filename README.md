# Notification Webhooks System

A real-time notification system built with FastAPI, PostgreSQL, and WebSockets that demonstrates webhook integration between services.

## Architecture

The system consists of three main components:

- **notifier-ui**: Main application with web interface and webhook endpoints
- **provider-sim**: Simulates an external service provider with async processing
- **postgres**: Database for storing messages and their delivery status

## Features

- ✅ Send messages via web interface
- ✅ Real-time status updates via WebSockets
- ✅ Webhook-based async communication between services
- ✅ Message persistence with PostgreSQL
- ✅ Containerized deployment with Docker Compose

## Quick Start

1. **Clone and start the services:**
   ```bash
   docker-compose up --build
   ```

2. **Access the application:**
   - Web Interface: http://localhost:8000
   - Provider Simulator: http://localhost:8001
   - PostgreSQL: localhost:5432

## Usage

### Sending Messages

1. Open http://localhost:8000 in your browser
2. Type a message in the text area
3. Click "Send Message"
4. Watch the status update in real-time (PENDING → DELIVERED/ERROR)

### API Endpoints

#### notifier-ui (Port 8000)

- `GET /` - Web interface
- `GET /api/messages?limit=N` - Fetch latest messages
- `POST /api/messages` - Create new message
- `POST /api/provider-callback` - Webhook endpoint for provider responses
- `WS /ws` - WebSocket for real-time updates

#### provider-sim (Port 8001)

- `POST /api/send` - Simulate message processing (2-5 second delay, 85% success rate)

## Message Flow

1. **User sends message** → notifier-ui creates DB record (status: PENDING)
2. **Background task** → notifier-ui calls provider-sim `/api/send`
3. **Provider processes** → 2-5 second delay, random success/failure
4. **Callback webhook** → provider-sim calls notifier-ui `/api/provider-callback`
5. **Status update** → Database updated, WebSocket broadcasts to all clients
6. **Real-time UI** → Status changes from PENDING to DELIVERED/ERROR

## Message Status

- `0` (PENDING) - Message created, waiting for processing
- `1` (DELIVERED) - Successfully processed by provider
- `2` (ERROR) - Failed processing

## Project Structure

```
notif_web_hooks/
├── docker-compose.yml          # Container orchestration
├── notifier-ui/               # Main application
│   ├── main.py               # FastAPI routes
│   ├── models.py             # Pydantic models
│   ├── database.py           # Database operations
│   ├── websocket_manager.py  # WebSocket handling
│   ├── services.py           # Business logic
│   ├── schema.sql            # Database schema
│   ├── static/index.html     # Web interface
│   ├── requirements.txt      # Python dependencies
│   └── Dockerfile           # Container definition
├── provider-sim/             # External service simulator
│   ├── main.py              # FastAPI simulation service
│   ├── requirements.txt     # Python dependencies
│   └── Dockerfile          # Container definition
└── README.md               # This file
```

## Development

### Running Locally

1. **Start services:**
   ```bash
   docker-compose up --build
   ```

2. **View logs:**
   ```bash
   docker-compose logs -f
   ```

3. **Stop services:**
   ```bash
   docker-compose down
   ```

### Database Schema

The system uses a single `messages` table:

```sql
CREATE TABLE messages (
    message_id SERIAL PRIMARY KEY,
    message_uuid UUID NOT NULL UNIQUE,
    status INTEGER NOT NULL DEFAULT 0,
    text TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### Environment Variables

- `DATABASE_URL` - PostgreSQL connection string
- `PROVIDER_SIM_URL` - Provider simulator endpoint

## Technologies

- **Backend**: FastAPI, Python 3.11
- **Database**: PostgreSQL 15 Alpine
- **Frontend**: Vanilla HTML/CSS/JavaScript with WebSockets
- **Containerization**: Docker & Docker Compose
- **Database Driver**: asyncpg
- **HTTP Client**: httpx

## Network Configuration

Services communicate via Docker network:
- notifier-ui ↔ provider-sim: HTTP REST API
- notifier-ui ↔ postgres: PostgreSQL protocol
- browser ↔ notifier-ui: HTTP + WebSocket

## Webhook Security Considerations

For production use, consider implementing:
- Authentication/authorization for webhook endpoints
- Request signature validation
- Rate limiting
- HTTPS/WSS encryption
- Origin validation for WebSocket connections

## License

This project is for demonstration purposes.