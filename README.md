# EdgeBuddy

A Flutter desktop chat application powered by Google's Gemma language model running locally via Flutter Gemma Desktop.

## Architecture

- **Frontend**: Flutter (Desktop - Windows/macOS/Linux)
- **Backend**: Flutter Gemma Desktop (gRPC-based LiteRT-LM server)
- **Model Format**: LiteRT-LM (`.litertlm` files)
- **Inference**: Local on-device inference with GPU acceleration support

## Features

- ✅ Local AI inference (privacy-focused, offline-capable)
- ✅ Real-time chat interface with streaming responses
- ✅ Copy messages with right-click or long-press
- ✅ Beautiful Material Design UI
- ✅ GPU acceleration support (when available)
- ✅ MediaPipe integration for image processing

## Requirements

- **Flutter**: 3.24.0 or higher
- **Dart**: 3.4.0 or higher
- **Java Runtime**: JRE 21 (automatically downloaded if not present)
- **Model Format**: LiteRT-LM `.litertlm` files (MediaPipe `.task` files are NOT supported on desktop)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd edgebuddy
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Build the LiteRT-LM Server (First Time Only)

The Flutter Gemma Desktop plugin requires the LiteRT-LM server JAR to be built:

```bash
cd ../flutter_gemma/litertlm-server

# macOS/Linux
./gradlew fatJar

# Windows
.\gradlew.bat fatJar
```

This creates a "fat JAR" file that will be automatically bundled with your app.

### 4. Download/Prepare the Model

**Important**: Desktop requires `.litertlm` format models, NOT `.task` files.

Download a compatible Gemma model in LiteRT-LM format:
- Check [AI Edge Model Garden](https://ai.google.dev/edge/litert/models) for available models
- Example: Gemma 2B IT LiteRT-LM model

The model can be:
- Downloaded automatically from a network URL (configured in code)
- Placed locally and referenced by file path
- Added to assets folder and referenced as an asset

### 5. Run the App

```bash
# Run on Windows
flutter run -d windows

# Run on macOS
flutter run -d macos

# Run on Linux (when supported)
flutter run -d linux
```

The plugin will automatically:
- Download JRE 21 if not present (~50MB, cached)
- Copy JAR to app bundle
- Extract native libraries
- Start gRPC server on a free port

## Usage

1. **Start the App** - Run `flutter run -d windows` (or your platform)
2. **Wait for Model Initialization** - The app will automatically install and load the model
3. **Chat** - Type your messages and press Enter or click Send
4. **Copy Messages** - Right-click (or long-press) any message to copy

## Project Structure

```
edgebuddy/
├── lib/
│   ├── src/
│   │   ├── features/
│   │   │   └── home/
│   │   │       ├── data/model/
│   │   │       │   └── chat_message.dart
│   │   │       └── home_screen.dart
│   │   └── services/
│   └── main.dart
├── pubspec.yaml
└── README.md
```

## Configuration

### Model Installation

The model is installed using Flutter Gemma's API. You can configure it in your code to:
- Download from network URL
- Load from local file path
- Load from assets folder

Example configuration:
```dart
await FlutterGemma.installModel(modelType: ModelType.gemmaIt)
    .fromNetwork('https://example.com/model.litertlm')
    .install();
```

### Model Options

```dart
final model = await FlutterGemma.getActiveModel(
  maxTokens: 2048,                          // Context size
  preferredBackend: PreferredBackend.gpu,   // GPU acceleration
);
```

## Troubleshooting

### Server Fails to Start

**Symptoms:** `Exception: Server failed to start`

**Solutions:**
1. Check Java is available: `java -version`
2. Ensure JAR was built successfully in `flutter_gemma/litertlm-server`
3. Check if port is already in use (server uses dynamic port allocation)
4. Increase heap size for large models

### Model Initialization Timeout

**Symptoms:** `TimeoutException: Server startup timed out`

**Solutions:**
1. Verify model file is in `.litertlm` format (not `.task`)
2. Check model file is not corrupted - redownload if needed
3. Insufficient memory - reduce `maxTokens` parameter
4. GPU driver issues - try `PreferredBackend.cpu`

### Wrong Model Format Error

**Symptoms:** Model loading fails with format error

**Solutions:**
1. Desktop requires `.litertlm` format ONLY
2. MediaPipe `.task` and `.bin` files are NOT compatible with desktop
3. Download a LiteRT-LM format model from AI Edge Model Garden

### gRPC Connection Failed

**Symptoms:** `GrpcError: UNAVAILABLE`

**Solutions:**
1. Server may have crashed - check console logs
2. Restart the app
3. Firewall blocking localhost - allow the port

### Native Library Not Found

**Symptoms:** `UnsatisfiedLinkError`

**Solutions:**
1. Re-run build to re-extract native libraries
2. Check library architecture matches your system (x64 vs ARM)
3. Ensure build scripts ran successfully

### PowerShell Execution Policy (Windows)

If build script fails on Windows:

```powershell
# Run as Administrator
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Development

### Architecture

The app uses Flutter Gemma Desktop which provides:
- Direct Dart API (no Python bridge needed)
- gRPC-based communication with LiteRT-LM server
- Automatic server lifecycle management
- Streaming response support

### Adding New Features

Key files:
- **UI**: `lib/src/features/home/home_screen.dart`
- **Models**: `lib/src/features/home/data/model/`
- **Services**: `lib/src/services/`

### Planned Features

- [ ] Multimodal support (images)
- [ ] Save/Load chat history
- [ ] Custom system prompts
- [ ] Multiple model support
- [ ] Model comparison mode

## Performance Tips

1. **Use GPU backend** when available for 2-5x faster inference
2. **Adjust maxTokens** based on your use case (lower = faster)
3. **Reuse chat sessions** instead of creating new ones
4. **Close models** when not needed to free GPU memory
5. **Pre-warm the model** by sending a short query at app start

## License

This project is for educational purposes.

## Credits

- **Google Gemma** - Language model
- **Flutter Gemma** - Desktop integration plugin
- **LiteRT-LM** - Inference engine for desktop
- **Flutter** - UI framework
- **MediaPipe** - Image processing (for MediaPipe features)
