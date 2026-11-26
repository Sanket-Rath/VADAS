# VADAS-India

VADAS-India (Vehicle Autonomous Driving Assistance System for Indian Roads) is a computer-vision prototype that analyzes a live camera feed or video. It detects road users and obstacles, segments the drivable area, estimates a path, and displays a suggested driving action in a web dashboard.

> **Safety notice:** This is a research/demo project, not a certified driver-assistance or autonomous-driving system. Its output may be inaccurate or delayed. Do not use it to control a vehicle or make real-world driving decisions.

## Published research

[View the published research paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11761303).

## Features

- Detects road users and objects using a YOLOv8 model trained for the Indian Driving Dataset (IDD).
- Segments the drivable area with a U-Net model.
- Estimates a trajectory and derives a suggested action from the perception results.
- Displays an annotated camera/video view, detections, system status, and suggested action.
- Supports a local camera, a named camera source, or a video file.

## Tech stack

| Area | Technologies |
| --- | --- |
| Backend and API | Python 3.11+, FastAPI, Uvicorn |
| Computer vision and inference | PyTorch, YOLOv8 (Ultralytics), U-Net, OpenCV, NumPy |
| Frontend | React 18, Vite 6, Tailwind CSS |
| Python environment | `uv` |

## Requirements

- Python 3.11 or newer (the repository currently pins Python 3.12 in `.python-version`)
- [`uv`](https://docs.astral.sh/uv/)
- Node.js 18+ and npm
- A webcam or video file for inference
- The trained model checkpoints described below

PyTorch uses CUDA when available and otherwise falls back to CPU. GPU inference requires a compatible NVIDIA driver; CPU inference may be slower.

## Model checkpoints

The trained model files are not included in this repository. Obtain them from the project’s training outputs or maintainers and place them at these exact paths:

```text
backend/checkpoints/yolo_idd_best.pt
backend/checkpoints/unet_drivable_best.pth
```

Checkpoint files (`*.pt` and `*.pth`) are excluded by `.gitignore` because they can be large. The backend starts without them, but the inference pipeline and dashboard will remain offline until both are available.

## Run locally

### 1. Install backend dependencies

From the repository root:

```powershell
uv sync
```

### 2. Install frontend dependencies

In a second terminal, from the repository root:

```powershell
cd frontend
npm ci
```

### 3. Start the backend

From the repository root, start the backend with the default camera (index `0`):

```powershell
uv run python run.py
```

To select another camera index:

```powershell
uv run python run.py --camera 1
```

To use a video file instead:

```powershell
uv run python run.py --video "C:\path\to\video.mp4"
```

The backend listens on `http://localhost:8000` by default. You can change its port with `--port`, for example `uv run python run.py --port 8080`.

### 4. Start the dashboard

In the frontend terminal:

```powershell
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Vite proxies `/api` requests to the backend at `http://localhost:8000`.

## API endpoints

FastAPI's interactive API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

| Endpoint | Description |
| --- | --- |
| `GET /api/health` | Backend, pipeline, camera, and GPU status |
| `GET /api/status` | Suggested action, reason, confidence, and FPS |
| `GET /api/detections` | Latest detected objects |
| `GET /api/trajectory` | Latest trajectory and steering information |
| `GET /api/frame` | Latest annotated frame as JPEG |

## Project layout

```text
backend/
  configs/       Detection and segmentation configuration
  data/          Dataset preparation and verification utilities
  inference/     Camera capture, inference pipeline, and annotations
  models/        Detection, segmentation, trajectory, and decision models
  training/      Training and evaluation scripts
  main.py        FastAPI application
frontend/
  src/           React dashboard and components
run.py           Backend launcher
pyproject.toml   Python dependencies and project configuration
uv.lock          Locked Python dependencies
```

## Troubleshooting

- **Pipeline is offline:** confirm that both checkpoint files are present at the paths above, then restart the backend.
- **Camera is not connected:** check that the camera is available to the operating system, try another index with `--camera`, and restart the backend.
- **Dashboard reports the backend offline:** make sure the backend is running on port `8000`. If you changed the backend port, update the `/api` proxy in `frontend/vite.config.js` to match.

