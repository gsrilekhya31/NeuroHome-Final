# NeuroHome — Final EEGNet + Interactive 3D Smart-Home Layout

This combined package uses the established EEGNet (CNN) backend from the working smart-home project and the interactive Three.js house-layout frontend. The Pure Transformer package is intentionally excluded.

## Included
- EEGNet-based P300 backend and existing prediction flow
- React + Vite frontend
- Interactive Three.js 3D dollhouse layout with room furnishings, rotation and zoom
- Six appliance controls: Television, Telephone, Lamp, Door, Window and Radio
- Existing 1.5-second decision-window and 0.40 confidence-threshold logic from the base backend

## Important model requirement
The trained EEGNet weights were not present in the supplied ZIP files. The backend expects `backend/models/p300_best_eegnet.keras` by default. Put your trained EEGNet model there, or set `NEUROHOME_MODEL` to its full path before starting the backend. The ZIP contains a note in `backend/models/` but does not contain fabricated or substitute weights.

## Run the backend
From the extracted `NeuroHome-Final` folder, install the backend dependencies and start the API:

```powershell
py -m pip install -r backend/requirements.txt
py -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

## Run the frontend
Open a second PowerShell window:

```powershell
cd frontend
npm install
npm install three
npm run dev
```

Open the local Vite URL printed in the terminal. The 3D house can be rotated by dragging and zoomed with the mouse wheel/trackpad.

## Notes
- The 3D frontend source comes from the supplied `NeuroHome-Architectural-Layout3d.zip`.
- The backend comes from `NeuroHome-SMART-HOME-ALL-SIGNALS-HIGHEST-FINAL.zip`; its prediction logic is retained.
- The 3D-layout ZIP's alternate backend was not used, to avoid replacing the selected base backend's prediction and appliance-mapping logic.
- This package has not been run on your Windows machine; confirm the trained model file is present before the evaluator demonstration.
