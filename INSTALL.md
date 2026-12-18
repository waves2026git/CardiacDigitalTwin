# Installation guide

Runs the doctor dashboard and the 3D heart twin on your own computer. Everything needed to run the demo is in the repository: the patient data, the trained model's results, the recommendations and the prebuilt Unity heart. You do **not** need Unity, the raw dataset or an API key.

> Not a medical device. Student prototype for learning and research.

## What you need

| Tool | Version | Check |
|---|---|---|
| Git | any | `git --version` |
| Node.js | 20 or newer (tested on 20.20) | `node -v` |
| Python | 3.11 or newer (tested on 3.12) | `python3 --version` |
| Browser | Chrome, Edge or Firefox with WebGL | |

About 1 GB of free disk space and an internet connection for the first install.

## 1. Get the code

```bash
git clone https://github.com/waves2026git/CardiacDigitalTwin.git
cd CardiacDigitalTwin
```

## 2. Install the dashboard (Node)

```bash
npm install
```

## 3. Install the data server (Python)

Linux or macOS:

```bash
cd python_backend
python3 -m venv venv
venv/bin/pip install -r requirements.txt
cd ..
```

Windows (PowerShell):

```powershell
cd python_backend
python -m venv venv
venv\Scripts\pip install -r requirements.txt
cd ..
```

## 4. Run

Use two terminals, both in the repository folder.

**Terminal 1: data server** (streams the selected patient's heartbeat to the 3D heart)

```bash
python_backend/venv/bin/python python_backend/server.py       # Windows: python_backend\venv\Scripts\python python_backend\server.py
```

It prints `ws://localhost:8765/control ... waiting for a selection` and keeps running.

**Terminal 2: dashboard**

```bash
npm run dev
```

Open the address it prints, usually <http://localhost:5173>.

## 5. Check that it works

1. The patient list shows 63 recordings (6 congested, 36 borderline, 21 not congested).
2. Click a patient. The detail panel shows the estimated lung pressure, the chance of congestion and a recommendation card.
3. The **Heart twin** panel loads the 3D heart (first load takes a few seconds) and starts beating. If the Python server is not running it stays still and says "Twin not connected".
4. Open the **Medicine simulator** tab and move the slider. The pressure, chance and heart colour change.

The dashboard works without the Python server; only the beating heart needs it.

## 6. Run the automatic checks (optional)

From the repository folder (use `venv\Scripts\python` on Windows):

```bash
python_backend/venv/bin/python python_backend/tests/test_stream.py                 # stream server: expect "stream checks passed"
python_backend/venv/bin/python -m hf_twin.recommendation.check_recommendation_rules  # expect "ALL CHECKS PASSED"
python_backend/venv/bin/python -m hf_twin.recommendation.check_congestion_band
npm run lint
npm run build                                                                        # builds the dashboard into dist/
```

## Optional: things you do not need for the demo

| Task | What it needs |
|---|---|
| Retrain or re-test the model (`hf_twin/ml_training/`) | The PhysioNet SCG-RHC dataset (not included; free download). Put it in `D:/CardiacDigitalTwin_data/scg-rhc` or set the `SCG_RHC_ROOT` environment variable. `hf_twin.inference.check_predict` also needs it. |
| Regenerate the recommendations (`hf_twin.recommendation.export_recommendations`) | A Jev API key in the environment variable `JEV_API_KEY` or in a git-ignored `.env` file at the repository root. The dashboard shows the precomputed file and never calls the service. |
| Rebuild the 3D heart | Unity 6000.4.1f1, open `unity/CardiacDigitalTwin`, then **Tools > Cardiac Twin > Build WebGL for dashboard**. The result goes to `public/unity/`. |

## Troubleshooting

| Problem | Fix |
|---|---|
| Heart says "Twin not connected" | Start the Python server (step 4, terminal 1) and reload the page. |
| `Address already in use` on port 8765 or 5173 | Another copy is running. Stop it, or on Linux/macOS find it with `ss -ltnp \| grep 8765`. |
| `ModuleNotFoundError` when starting the server | You used the system Python. Use `python_backend/venv/bin/python` as shown. |
| `ENOSPC` or file-watch errors from `npm run dev` on Linux | Raise the limit: `sudo sysctl fs.inotify.max_user_watches=524288`. |
| Blank heart panel, no 3D heart | Your browser needs WebGL. Try Chrome, and check `chrome://gpu`. |
| `pip install` fails on a very new or old Python | Use Python 3.11 or 3.12. |
