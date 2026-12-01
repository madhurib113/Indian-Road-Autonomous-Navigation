# Road Guardian

**Adaptive Path Planning and Collision Avoidance for Autonomous Vehicles on Unstructured Indian Roads**

Road Guardian is a camera-based autonomous driving prototype developed for Smart India Hackathon 2026 (SIH26037). It focuses on obstacle detection, object tracking, trajectory prediction and adaptive path planning in road environments where lane markings may be unclear or unavailable.

The system processes camera frames, tracks surrounding road users, evaluates potential collision risks and selects a suitable path based on obstacle proximity and estimated drivable space.

## Features

- Object detection using YOLO
- Multi-object tracking using ByteTrack
- Future position estimation using object movement history
- Collision risk assessment using a predefined danger zone
- Generation and evaluation of five candidate paths
- Drivable-area constraint checking
- Safety supervision with SAFE, CAUTION and EMERGENCY BRAKE states
- Vehicle control using Pure Pursuit steering and PID speed control
- Video-based and CARLA simulation support
- Web dashboard for monitoring simulation and telemetry

## Tech Stack

- **Language:** Python
- **Object Detection:** YOLO
- **Object Tracking:** ByteTrack
- **Computer Vision:** OpenCV
- **Numerical Processing:** NumPy
- **Deep Learning:** PyTorch
- **Backend:** FastAPI
- **Frontend:** HTML, CSS, JavaScript
- **Simulation:** CARLA

## Project Structure

```text
Road-Guardian/
│
├── control/          # Steering and speed controllers
├── perception/       # Object detection
├── planning/         # Candidate path generation and evaluation
├── prediction/       # Trajectory prediction
├── risk/             # Collision risk assessment
├── safety/           # Safety supervision
├── scene/            # Drivable-area representation
├── simulation/       # CARLA and mock simulation interfaces
├── tracking/         # Object tracking
├── utils/            # Visualization utilities
│
├── web/
│   ├── server.py     # FastAPI server
│   └── static/       # Dashboard frontend
│
├── tests/            # Automated tests
├── docs/             # Project documentation
│
├── main.py           # Video-based pipeline
├── main_carla.py     # CARLA/mock simulation pipeline
├── requirements.txt
├── road_video.mp4
└── yolo26n.pt
```

## How It Works

1. **Detection:** YOLO identifies objects in each camera frame.
2. **Tracking:** ByteTrack assigns tracking IDs and maintains object identities across frames.
3. **Prediction:** Recent object positions are used to estimate future positions.
4. **Risk Assessment:** Predicted positions are checked against the ego vehicle's predefined danger corridor.
5. **Path Planning:** Five candidate paths are generated and evaluated using obstacle proximity, predicted positions and drivable-area constraints.
6. **Safety Check:** The selected path is evaluated by the Safety Supervisor.
7. **Control:** Steering, throttle and braking commands are generated based on the safety state.

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd Road-Guardian
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Make sure `yolo26n.pt` and the sample video `road_video.mp4` are available in the project root.

## Running the Project

### 1. Web Dashboard

```bash
python -m web.server
```

Open `http://127.0.0.1:8000` in your browser.

### 2. Video-Based Pipeline

```bash
python main.py
```

This runs the perception, tracking, prediction, risk assessment and path-planning pipeline using the sample video.

### 3. Mock Simulation

```bash
python main_carla.py --mock --video road_video.mp4
```

### 4. CARLA Simulation

Start the CARLA simulator and run:

```bash
python main_carla.py --host 127.0.0.1 --port 2000 --town Town01
```

CARLA requires a separately installed Python API compatible with the simulator version.

## Testing

Run the available automated tests using:

```bash
python -m unittest discover -s tests -v
```

Live YOLO inference and CARLA simulation should also be tested in their respective runtime environments.

## Current Limitations

- Trajectory prediction currently uses linear extrapolation in image coordinates.
- Collision risk is evaluated using a predefined image-space danger zone.
- Drivable-area estimation currently uses a geometric road mask.
- Candidate paths are generated in image space.
- LiDAR integration and camera–LiDAR fusion are not currently implemented.

## Future Work

- Improved drivable-area segmentation
- More accurate trajectory prediction
- Depth-aware obstacle distance estimation
- Camera–LiDAR sensor fusion
- Improved collision-risk estimation
- More adaptive path generation for complex road environments

## Project Information

| | |
|---|---|
| Project | Road Guardian |
| Competition | Smart India Hackathon 2026 |
| Problem Statement ID | SIH26037 |
| Team Name | Hakuna Matata |
| Team ID | 58 |

## References

- [Ultralytics YOLO](https://docs.ultralytics.com/)
- [ByteTrack](https://github.com/ifzhang/ByteTrack)
- [OpenCV](https://opencv.org/)
- [PyTorch](https://pytorch.org/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [CARLA Simulator](https://carla.org/)
- [India Driving Dataset](https://idd.insaan.iiit.ac.in/dataset/download/)
