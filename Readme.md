# FocusFlow

An ADHD-friendly study assistant that uses real-time head pose detection to estimate focus levels and provide intelligent task management, scheduling, and accessibility features.

## Overview

FocusFlow is a lightweight, locally-run web application built with Flask that helps users with ADHD maintain focus during study sessions. It combines computer vision-based focus estimation with an intelligent task buddy, voice commands, and comprehensive accessibility features to create a supportive studying environment.

---

## Key Features

### Focus Tracking
- **Real-time Focus Estimation**: Uses OpenCV and MediaPipe to detect head pose and convert it into a focus score (0.1–1.0)
- **Live Analytics**: Tracks deep-focus time, distraction counts, consistency metrics, and peak insight windows
- **MJPEG Stream**: Video feed with focus overlay accessible at `/video_feed`

### Task Management
- **Smart Task Planning**: Create, edit, and organize tasks with hierarchical subtasks
- **Auto-generated Subtasks**: AI-powered breakdown of complex tasks into manageable steps
- **Timers & Break Suggestions**: Built-in timers and dopamine-break recommendations
- **Schedule Generation**: Automatic daily schedule suggestions based on task priority and focus patterns

### Voice Commands
- Toggle camera/microphone on and off
- Add/remove tasks and schedule items
- Change accessibility settings and navigate sections
- Natural language intent parsing for user actions

### Accessibility & Customization
- **Dyslexia-Friendly Font**: OpenDyslexic support for enhanced readability
- **Dark Mode & Contrast Levels**: Multiple visual themes for light-sensitive users
- **Color-Blind Mode**: Special color palettes for different types of color blindness
- **Sidebar Visibility Toggle**: Customizable interface layout
- **Multi-Language Support**: Language selection for internationalization

### Persistence
- Settings and analytics saved to `focusflow_state.json`
- Automatic state recovery on application restart
- In-memory task storage (resets each session by design)

---

## Project Structure

```
focusflow/
├── app.py                    # Main Flask application (core logic, APIs, background workers)
├── requirements.txt          # Python dependencies
├── runtime.txt              # Python runtime version specification
├── Procfile                 # Deployment configuration for Heroku/Procfile runners
├── start.sh                 # Shell script to start the application
├── focusflow_state.json     # Persistent state storage (settings & analytics)
├── templates/
│   └── index.html           # Single-page application UI
└── static/                  # Static assets (CSS, JavaScript)
```

---

## Installation & Setup

### Prerequisites
- Python 3.10 or higher
- Webcam (required for focus tracking)
- Modern web browser with camera permissions support

### Quick Start

1. **Create a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   python app.py
   ```
   The app will start on `http://localhost:5000` by default.

5. **Open in browser:**
   - Navigate to `http://localhost:5000`
   - Allow camera access when prompted
   - Start tracking your focus!

---

## Usage

### Dashboard
- Monitor real-time focus score
- View current task and timer
- Access live analytics and metrics
- Quick command buttons for camera/mic toggles

### Tasks Panel
- Create new tasks with descriptions
- Break tasks into subtasks
- Mark subtasks complete
- Set task priorities and deadlines

### Analytics
- Deep Focus Duration: Total time spent in high-focus state
- Distraction Count: Number of focus breaks detected
- Consistency Score: Stability of focus over the session
- Peak Insight Window: Most productive time period

### Voice Commands
Simply speak one of these commands:
- "Start recording" / "Stop recording" — Toggle camera
- "Add task: [description]" — Create a new task
- "Remove task: [name]" — Delete a task
- "Dark mode" / "Light mode" — Toggle themes
- "Help" — Get command suggestions

### Settings
- Accessibility options (font, contrast, colors)
- Focus estimation sensitivity
- Break reminder frequency
- Buddy intervention level

---

## Configuration

### Webcam Settings
- Camera auto-initializes on startup
- Graceful degradation if camera unavailable
- Can be toggled on/off via UI or voice commands

### Focus Thresholds
The `FocusPredictor` module classifies head deviation:
- **0.00–0.10**: Very focused (score: 1.0)
- **0.10–0.35**: Moderate focus (score: 0.1–1.0, linear scale)
- **0.35+**: Distracted (score: 0.1)

### Port Configuration
Default port: `5000`  
To change, edit line in `app.py`:
```python
app.run(host='0.0.0.0', port=your_port, debug=False)
```

---

## API Endpoints (High-Level)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serve the single-page application |
| `/video_feed` | GET | MJPEG stream of camera with focus overlay |
| `/api/state` | GET | Current state (focus, tasks, settings, analytics) |
| `/api/analytics` | GET | Live analytics snapshot |
| `/api/ai_insight` | GET | AI-generated insights and suggestions |
| `/api/voice_command` | POST | Process voice intent commands |
| `/api/add_task` | POST | Create a new task |
| `/api/toggle_subtask` | POST | Mark subtask as complete/incomplete |
| `/api/remove_task` | POST | Delete a task |
| `/api/task/<id>` | DELETE | Remove task by ID |
| `/api/schedule` | GET | Get suggested daily schedule |
| `/api/settings` | POST | Update user settings |

For detailed API documentation, see [ARCHITECTURE.md](../ARCHITECTURE.md)

---

## Background Processes

### Camera Loop (`camera_loop()`)
- Runs continuously in a background thread
- Captures webcam frames at ~30 FPS
- Applies MediaPipe Pose detection
- Updates focus metrics and analytics
- Publishes MJPEG frames for UI streaming

### Buddy Suggester (`dopamine_suggester()`)
- Monitors focus levels periodically
- Sends break reminders when focus drops
- Suggests dopamine-boosting activities
- Runs asynchronously without blocking the UI

---

## Troubleshooting

### Camera Not Working
- Ensure OpenCV and MediaPipe are installed: `pip install -r requirements.txt`
- Grant camera permissions in browser settings
- Check if another application is using the camera: `lsof -i :5000` (macOS)
- Try restarting the application

### Port Already in Use
- Find which process is using port 5000:
  ```bash
  lsof -i :5000  # macOS/Linux
  netstat -ano | findstr :5000  # Windows
  ```
- Stop the conflicting process or change the port in `app.py`

### Slow Installation on Apple Silicon
- Prefer prebuilt `opencv-python` wheels
- Avoid building from source
- Consider using: `pip install opencv-python --only-binary :all:`

### Application Crashes on Startup
- Check Python version (requires 3.10+): `python3 --version`
- Verify all dependencies: `pip install -r requirements.txt`
- Clear old state file: `rm focusflow_state.json` (will be regenerated)

### Focus Tracking Inaccurate
- Ensure adequate lighting in your workspace
- Position camera at eye level
- Adjust `FIDGET_LOW` and `FIDGET_HIGH` thresholds in `app.py` for your setup

---

## Dependencies

- **Flask** (3.0.0) — Web framework and API server
- **OpenCV** (4.8.1.78) — Computer vision and video capture
- **MediaPipe** (0.10.11) — Pose and head detection models
- **NumPy** (1.24.3) — Numerical computations
- **SpeechRecognition** (3.10.0) — Voice command processing
- **pyttsx3** (2.90) — Text-to-speech for buddy responses
- **PyAudio** (0.2.14) — Audio input/output handling
- **Flask-SocketIO** — WebSocket support for real-time updates
- **Gunicorn** — Production WSGI server

For a complete list with exact versions, see [requirements.txt](requirements.txt)

---

## Deployment

### Local Development
```bash
python app.py
```

### Using the Start Script
```bash
bash start.sh
```

### Production with Gunicorn
```bash
gunicorn -w 1 -b 0.0.0.0:5000 app:app
```

### Heroku Deployment
The `Procfile` and `runtime.txt` are configured for Heroku:
```bash
git push heroku main
```

---

## Performance Notes

- **Single-threaded camera processing** for reliability on resource-constrained devices
- **Background worker threads** for dopamine suggestions and non-blocking I/O
- **JSON-based persistence** for lightweight, portable state storage
- **MJPEG streaming** for low-latency video feed
- **Graceful degradation** if CV libraries are unavailable

---

## Known Limitations

- **Tasks reset each session** by design (persisted to disk but not restored on restart)
- **Single webcam** support only
- **Local storage only** (no cloud sync)
- **Single-user application** (designed for individual use)

---

## Future Enhancements

- [ ] Multi-user support with cloud sync
- [ ] Advanced machine learning for personalized focus profiles
- [ ] Integration with calendar and email systems
- [ ] Mobile companion app
- [ ] Team/classroom analytics dashboard
- [ ] Extended voice command vocabulary

---

## Contributing

For bug reports, feature requests, or contributions, please refer to the main project repository documentation.

---

## License

MIT License — See the repository root for full license text.

---

## Support & Questions

For issues or questions:
1. Check the [Troubleshooting](#troubleshooting) section
2. Review [ARCHITECTURE.md](../ARCHITECTURE.md) for technical details
3. Consult the main [README.md](../README.md) for project overview

---

**Last Updated**: March 2026  
**Project**: FocusFlow — ADHD-Friendly Study Assistant
