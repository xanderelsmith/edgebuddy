# Quick Start Guide

Get EdgeBuddy running in 2 simple steps!

## 🚀 Quickest Method (Recommended)

### Step 1: Start Python Backend

Open a terminal in the project directory and run:

```bash
cd python_backend
start_simple.bat
```

**First time:** Will download Gemma 2B model (~5GB) automatically.  
**After that:** Starts instantly!

Wait for the message:
```
Server ready at http://localhost:8000
```

### Step 2: Run Flutter App

Open a NEW terminal and run:

```bash
flutter run -d windows
```

## That's It! 🎉

The app will:
1. Connect to the Python backend
2. Initialize the Gemma model (auto-downloads first time)
3. Show "Hello! I'm EdgeBuddy..." when ready
4. Start chatting!

---

## Alternative: Use Local .task File

If you already have a `gemma-3n-E2B-it-int4.task` file:

1. Place it in project root
2. Run: `python_backend\start_server.bat` (not start_simple.bat)
3. Run Flutter app

See `python_backend/TROUBLESHOOTING.md` for details.

---

## Troubleshooting

**"Python backend not running"**
- Make sure Step 2 is completed
- Check that `http://localhost:8000` is accessible

**"Model file not found"**
- Verify the model path in Step 1
- Check file name matches: `gemma-3n-E2B-it-int4.task`

**"Module not found" in Python**
```bash
cd python_backend
pip install -r requirements.txt
```

## Tips

- **Right-click messages** to copy them
- **Refresh button** (top-right) reloads the model
- **Server logs** show in the Python terminal
- **API docs** at: http://localhost:8000/docs

Need help? Check the full README.md

