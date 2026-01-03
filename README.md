# EdgeBuddy

A Flutter desktop chat application powered by Google's Gemma language model running locally via Python backend.

## Architecture

- **Frontend**: Flutter (Desktop - Windows)
- **Backend**: Python FastAPI server with MediaPipe GenAI
- **Model**: Gemma 3 Nano (runs locally on your machine)

## Features

- ✅ Local AI inference (privacy-focused, offline-capable)
- ✅ Real-time chat interface
- ✅ Copy messages with right-click or long-press
- ✅ Beautiful Material Design UI
- ✅ Streaming responses
- ✅ Undo/Redo support (in development)
- Rive animated girl animation


## Setup Instructions

### 1. Download the Gemma Model

Download the Gemma 3 Nano model from HuggingFace:
- [Gemma 3 Nano E2B](https://huggingface.co/google/gemma-3n-E2B-it-litert-preview)

Place the model file in the project directory:
```
C:\Users\Alexander\StudioProjects\edgebuddy\gemma-3n-E2B-it-int4.task
```

### 2. Setup Python Backend

1. Navigate to the python_backend directory:
   ```bash
   cd python_backend
   ```

2. **Option A: Use the batch script (Easiest)**
   ```bash
   start_server.bat
   ```

3. **Option B: Manual setup**
   ```bash
   # Create virtual environment
   python -m venv venv
   
   # Activate virtual environment
   venv\Scripts\activate
   
   # Install dependencies
   pip install -r requirements.txt
   
   # Start server
   python server.py
   ```

The server will start at `http://localhost:8000`

### 3. Run Flutter App

In a new terminal:

```bash
# Get dependencies
flutter pub get

# Run the app
flutter run -d windows
```

## Usage

1. **Start Python Backend** - Run `start_server.bat` in the `python_backend` folder
2. **Start Flutter App** - Run the Flutter app
3. **Chat** - Type your messages and press Enter or click Send
4. **Copy Messages** - Right-click (or long-press on mobile) any message to copy

## Project Structure

```
edgebuddy/
├── lib/
│   ├── src/
│   │   ├── features/
│   │   │   └── home/
│   │   │       ├── data/model/
│   │   │       │   ├── chat_message.dart
│   │   │       │   └── command.dart
│   │   │       ├── domain/
│   │   │       │   └── commmand_manager.dart
│   │   │       └── home_screen.dart
│   │   └── services/
│   │       └── gemma_api_service.dart
│   └── main.dart
├── python_backend/
│   ├── server.py              # FastAPI server
│   ├── requirements.txt       # Python dependencies
│   ├── start_server.bat      # Windows startup script
│   └── README.md             # Backend documentation
└── README.md                 # This file
```

## API Endpoints

- `GET /` - Health check
- `POST /api/init` - Initialize Gemma model
- `POST /api/chat` - Send chat message
- `GET /api/status` - Get server status
- `POST /api/reset` - Reset chat session

API documentation available at: `http://localhost:8000/docs`

## Troubleshooting

### Python Backend Not Starting

**Port already in use:**
```bash
netstat -ano | findstr :8000
taskkill /PID <PID> /F
```

**Missing dependencies:**
```bash
cd python_backend
pip install -r requirements.txt --upgrade
```

### Flutter App Can't Connect

1. Make sure Python backend is running (`http://localhost:8000`)
2. Check firewall settings
3. Verify the model path in `home_screen.dart` line 53

### Model Not Loading

1. Verify model file exists at the specified path
2. Check model file permissions
3. Ensure you have enough RAM (Gemma 3 Nano requires ~4-8GB)

## Development

### Adding New Features

The app uses a clean architecture pattern:
- **UI**: `lib/src/features/home/home_screen.dart`
- **Services**: `lib/src/services/`
- **Models**: `lib/src/features/home/data/model/`
- **Domain Logic**: `lib/src/features/home/domain/`

### Planned Features

- [ ] Multimodal support (images)
- [ ] Undo/Redo for messages
- [ ] Save/Load chat history
- [ ] Custom system prompts
- [ ] GPU acceleration support

## License

This project is for educational purposes.

## Credits

- **Google Gemma** - Language model
- **MediaPipe GenAI** - Inference engine
- **Flutter** - UI framework
- **FastAPI** - Backend framework
