# Gesture World Builder (OpenCV + MediaPipe)

An interactive prototype inspired by "an infinite world builder with gestures": point your hand at on-screen dials and pinch to set three parameters — biology, tech, culture — then hold an open palm for ~1s to generate a new speculative world title and blurb. Runs locally with OpenCV + MediaPipe and optionally calls an LLM (Gemini or OpenAI) if you set an API key.

## Features
- Real-time hand tracking with MediaPipe Hands
- Three neon-style HUD dials controllable by pinch-and-rotate
- Open-palm hold to trigger generation
- LLM support: Gemini 1.5 Flash or OpenAI (fallback deterministic text if no key)

## Requirements
- Python 3.10–3.12 recommended
- Windows, macOS, or Linux with a webcam

## Setup (Windows PowerShell)
```powershell
# 1) Create and activate a virtual env (recommended)
python -m venv .venv; .\.venv\Scripts\Activate.ps1

# 2) Install dependencies
pip install -r requirements.txt

# 3) (Optional) Set an API key for LLM text
# For Gemini:
$env:GEMINI_API_KEY = "<your_key>"
# Or for OpenAI:
$env:OPENAI_API_KEY = "<your_key>"
```

## Run
```powershell
python -m app.main --camera 0 --width 1280 --height 720
```
Keys: press Q or Esc to quit. Use `--no-flip` to disable mirroring if needed.

## Gestures
- Cursor: index fingertip
- Grab: pinch thumb + index (shows green cursor)
- Adjust a dial: pinch near a dial and rotate around it to change the value
- Generate world: open palm (not pinching) and hold steady ~1 second

## Notes & Troubleshooting
- If the window is black or slow, reduce resolution: `--width 640 --height 480`.
- If hand isn’t detected, ensure good lighting and your whole hand is visible.
- MediaPipe may auto-download models on first run; allow a few seconds.
- If you don’t set an API key, the app uses a deterministic fallback generator.

## Project Layout
```
app/
  main.py          # camera loop, gesture logic, HUD wiring
  hand_tracking.py # MediaPipe wrapper and helpers
  hud.py           # dials and overlay rendering
  worldgen.py      # LLM + fallback world generator
  utils.py         # timers, helpers
requirements.txt
README.md
```
 License & Attribution
This project is open source but please respect the creator's work:

✅ Fork it and give it a ⭐
✅ Share it with proper attribution to @tubakhxn
✅ Modify it for your own projects (with credit)
✅ Learn from it and build something even cooler!
Please DON'T:

❌ Copy without giving credit to the original creator
❌ Claim it as your own work
❌ Remove attribution from the code
🙏 Credits & Acknowledgments
Original Concept & Implementation: @tubakhxn
AI Computer Vision: MediaPipe by Google
Graphics Processing: OpenCV
Inspired by: Cyberpunk 2077, Ghost in the Shell, The Matrix
🤝 Contributing
Want to make this even more awesome? Contributions are welcome!

Fork this repository
Create a feature branch
Make your epic improvements
Submit a pull request
Get featured as a contributor!
Please maintain attribution to @tubakhxn as the original creator.

Made with ❤️ by @tubakhxn for cyberpunk enthusiasts and AR developers!

"I would rather be a cyborg than a goddess." - Donna Haraway

⭐ Don't forget to star this repo if you found it awesome! ⭐

Use your index fingertip as a cursor
Pinch (thumb + index finger) to grab and adjust dials (cursor will turn green when pinching)
Rotate your pinched hand near the dials to adjust their values
Hold an open palm steady for about 1 second to generate a world
To quit the application, press 'Q' or 'Esc' on your keyboard.

Based on the project documentation and code analysis, this Gesture World Builder is an innovative interactive application that lets you create speculative worlds using hand gestures. Here's what you can do with it:

Interactive Controls

You see three neon-style dials on the screen that control different aspects of world generation:
Biology
Technology
Culture
Your hand movements are tracked in real-time through your webcam
Hand Gestures

Point with your index finger to move the cursor
Pinch (bring thumb and index finger together) to interact with dials
When pinching, the cursor turns green to show you're in "grab" mode
While pinching, rotate your hand near a dial to adjust its value
Hold up an open palm (not pinching) for about 1 second to trigger world generation
World Generation
The app can generate unique speculative world descriptions based on your dial settings in two modes:

AI-Powered Mode (if you set up API keys):
Uses Gemini 1.5 Flash or OpenAI to generate creative, unique world descriptions
Each generation is influenced by the values you set on the three dials
Fallback Mode (without API keys):
Uses a built-in deterministic generator
Still creates interesting world descriptions based on your dial settings
Customization Options

You can adjust the camera settings (resolution, camera index)
Option to mirror/flip the camera view (--no-flip to disable)
Adjustable resolution if you need better performance
It's essentially a creative tool that turns your hand movements into a way to explore and generate different speculative worlds, combining elements of biology, technology, and culture based on how you set the dials. Each generated world is unique and influenced by the parameters you set through the gesture-controlled interface.
