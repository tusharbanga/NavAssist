<div align="center">

# NavAssist

**Voice-guided navigation and camera-based object alerts for people with visual impairments**

[![Open NavAssist](https://img.shields.io/badge/Open_web_app-155E75?style=for-the-badge&logo=vercel&logoColor=white)](https://navigationassist.vercel.app/)

[How it works](#how-it-works) · [Architecture](#architecture) · [Local setup](#local-setup) · [API examples](#api-examples)

</div>

NavAssist combines voice input, walking directions and object detection in a browser. The interface turns selected camera detections into short spoken cues and vibration patterns so users can get feedback without continuously watching a screen.

> [!IMPORTANT]
> NavAssist is an accessibility prototype. It cannot establish that a path is clear or measure an obstacle’s distance. The SOS endpoints currently log requests and return acknowledgments. They do not contact emergency services or notify a trusted contact.

## How it works

| Interaction | What happens |
| --- | --- |
| Speak a destination | The browser captures speech. The command parser recognizes phrases such as “Navigate to Central Park” and extracts the destination. |
| Review a route | The interface uses location and mapping services to display a route. The backend provides walking directions and step updates. |
| Scan the surroundings | The browser captures individual frames and uploads them to FastAPI. OpenCV decodes each image and YOLOv8n detects objects. |
| Receive a cue | The interface prioritizes a central detection, announces its position and triggers a vibration pattern on supported devices. |

### From camera frame to spoken cue

Imagine a frame contains a person near the left edge and another object directly ahead. Reading every detection aloud would make the next cue harder to hear. NavAssist selects one result, gives priority to the center of the frame, and suppresses consecutive repeats of the same label and position.

The [backend](./backend/main.py) filters low-confidence detections and small bounding boxes. It then uses the horizontal center of each remaining box to assign a direction.

| Box center as a percentage of frame width | Direction | Example at 1,000 px |
| --- | --- | --- |
| Below 35% | Slightly left | 200 px |
| 35% to 65%, inclusive | Ahead | 500 px |
| Above 65% | Slightly right | 800 px |

The [React screen](./frontend/src/pages/MainScreen.tsx) samples frames every 1.5 seconds while detection is active. An empty result means no object passed the filters in that frame. It does not guarantee a clear path.

## Architecture

![NavAssist architecture showing the React interface, FastAPI services, mapping, speech and device feedback](./assets/1.png)

### Camera data flow

```mermaid
flowchart TD
    A[Browser camera] --> B[React frame capture]
    B -->|Multipart image| C[FastAPI /detect-image]
    C --> D[OpenCV image decoding]
    D --> E[YOLOv8n inference]
    E --> F[Filter boxes and assign directions]
    F -->|Object labels and positions| G[React alert selection]
    G -->|New cue| H[Speech synthesis]
    G -->|Supported device| I[Vibration pattern]
```

| Component | Source |
| --- | --- |
| React, TypeScript and Vite | [Main screen](./frontend/src/pages/MainScreen.tsx) · [API client](./frontend/src/lib/api.ts) |
| Browser capabilities | [Speech](./frontend/src/hooks/useSpeech.ts) · [Camera](./frontend/src/hooks/useCamera.ts) · [Location](./frontend/src/hooks/useLocation.ts) · [Vibration](./frontend/src/hooks/useVibration.ts) |
| Maps and navigation | [Map view](./frontend/src/components/MapSection.tsx) · [Navigation steps](./frontend/src/components/NavigationSteps.tsx) |
| Authentication | [Firebase setup](./frontend/src/lib/firebase.ts) · [Auth context](./frontend/src/contexts/AuthContext.tsx) |
| Python, FastAPI, OpenCV and Ultralytics | [API and detection logic](./backend/main.py) · [Dependencies](./backend/requirements.txt) |

<details>
<summary><strong>Explore the repository structure</strong></summary>

![NavAssist repository structure with frontend, backend, model and asset directories](./assets/2.png)

Start with `frontend/src/pages/MainScreen.tsx` for user interactions and `backend/main.py` for registered endpoints. The diagrams are conceptual overviews. Files under `backend/Future_modules/` are separate from the active API.

</details>

## Local setup

Use Node.js with npm, Python 3.11, and a browser that supports the device features you want to try. Run the frontend and backend in separate terminals.

### 1. Clone the repository

```bash
git clone https://github.com/tusharbanga/NavAssist.git
cd NavAssist
```

### 2. Start FastAPI

From the repository root on macOS or Linux, run

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Start the server inside `backend/` so it can resolve the bundled `yolov8n.pt` weights. Open the [interactive API docs](http://localhost:8000/docs) to inspect the request formats.

### 3. Start the web app

In a second terminal, start from the repository root.

```bash
cd frontend
npm install
npm run dev
```

Open [localhost:8080](http://localhost:8080). Grant camera, microphone and location access only for the features you want to try. For a camera demo, use a stationary device and a controlled scene.

### 4. Configure a separate deployment

- **Backend URL** — The [API client](./frontend/src/lib/api.ts) points to `http://localhost:8000`. Change `API_BASE` to your deployed HTTPS API before building a hosted frontend. A working web page alone does not confirm that detection or routing is connected.
- **Maps** — Replace the embedded key in the route handler with `os.environ["GOOGLE_MAPS_API_KEY"]` and supply your own server-side credential. Setting the variable alone will not override the current literal.
- **Firebase** — Configure your own Firebase project and authorized domains in the frontend. Restrict backend origins to your deployed client.
- **Privacy** — Camera frames and location data can leave the browser. Review backend logging before testing with real users, especially for contact details and coordinates.

## API examples

### Parse a voice command

```bash
curl -X POST http://localhost:8000/process-command \
  -H 'Content-Type: application/json' \
  -d '{"text":"Navigate to Central Park"}'
```

Expected response

```json
{"intent":"NAVIGATE","destination":"central park"}
```

### Analyze a local image

Replace the example path with an image you have permission to use.

```bash
curl -X POST http://localhost:8000/detect-image \
  -F "file=@/path/to/scene.jpg"
```

The response contains an `objects` array. Each entry combines a detected label with its horizontal position.

## Development checks

Run these commands from `frontend/` to lint the code, run the configured Vitest suite and build the production bundle.

```bash
npm run lint
npm test
npm run build
```

---

Maintained by [Tushar Banga](https://github.com/tusharbanga)
