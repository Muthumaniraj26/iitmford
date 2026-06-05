# CADAM — Computer-Aided Design Automation Matrix
### Automated BIW Checking Fixture Design System | Ford / Automotive Engineering

---

## 📌 Overview

**CADAM** (Computer-Aided Design Automation Matrix) is an end-to-end intelligent system that automates the design of **Body-In-White (BIW) checking fixtures** for automotive panels (hoods, doors, panels, etc.).

Given a STEP CAD file (`.stp`) of an automotive body panel, CADAM automatically:

1. **Ingests** the 3D CAD geometry using OpenCASCADE
2. **Extracts** key geometric hook points (pin holes, rest surfaces)
3. **Plans** the fixture layout using CrewAI multi-agent AI
4. **Visualizes** the checking fixture in a real-time 3D browser viewport (Three.js)
5. **Generates** professional 2D engineering drafting blueprints (Matplotlib)
6. **Produces** a Bill of Materials (BOM) for procurement

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     CADAM Pipeline                       │
│                                                         │
│  ┌───────────┐    ┌──────────────┐    ┌──────────────┐ │
│  │ CAD Input  │───▶│ Mesh Parser  │───▶│  CrewAI      │ │
│  │ (.stp file)│    │ (OpenCASCADE)│    │  Agents (AI) │ │
│  └───────────┘    └──────────────┘    └──────┬───────┘ │
│                         │                     │          │
│                   hood_mesh.stl        fixture_plan.json │
│                         │                     │          │
│                   ┌─────▼─────────────────────▼──────┐  │
│                   │        CADAM Frontend             │  │
│                   │   React + Vite + Three.js         │  │
│                   │                                   │  │
│                   │  ┌─────────────┐ ┌─────────────┐ │  │
│                   │  │ Viewport 1  │ │ Viewport 2  │ │  │
│                   │  │ BIW Fixture │ │ Tooling     │ │  │
│                   │  │ + Hood STL  │ │ Units       │ │  │
│                   │  └─────────────┘ └─────────────┘ │  │
│                   │                                   │  │
│                   │  ┌─────────────────────────────┐  │  │
│                   │  │  2D Engineering Blueprint   │  │  │
│                   │  │  (Matplotlib PNG)           │  │  │
│                   │  └─────────────────────────────┘  │  │
│                   └───────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 🧰 Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **CAD Parsing** | OpenCASCADE / CadQuery | STEP file ingestion & tessellation |
| **Mesh Processing** | trimesh | STL export, bounds extraction, wireframe |
| **AI Planning** | CrewAI + Google Gemini | Multi-agent fixture layout reasoning |
| **Backend Server** | Nitro (Node.js) | API route for CAD file upload |
| **Frontend** | React + TypeScript + Vite | Interactive dashboard |
| **3D Rendering** | Three.js | Real-time 3D fixture visualization |
| **2D Drafting** | Matplotlib + scipy | Engineering blueprint generation |
| **Data Format** | JSON | Structured fixture plan data exchange |

---

## 📁 Project Structure

```
z:\project\ford\
│
├── code/                          # Python backend automation engine
│   ├── main.py                    # Master pipeline entrypoint (run this first)
│   ├── mesh_parser.py             # CAD/STEP → STL converter (OpenCASCADE)
│   ├── fixture_crew.py            # CrewAI multi-agent fixture planning
│   ├── generate_2d_drawing.py     # Matplotlib 2D engineering blueprint generator
│   └── vector_db_setup.py        # Vector database setup (optional)
│
├── dataset/
│   ├── cad/
│   │   └── hood_assembly.stp      # Ford hood STEP file (sample input)
│   └── final_fixture_plan.json    # AI-generated fixture layout plan (output)
│
├── hyundai-ix20-hood-1.snapshot.1/
│   └── hyundai_ix20_hood.stp      # Hyundai hood STEP file (alternative input)
│
├── CADAM-master/                  # Frontend React/Vite application
│   ├── public/
│   │   ├── hood_mesh.stl          # Exported binary STL mesh (auto-generated)
│   │   ├── final_fixture_plan.json # Fixture plan copy served to frontend
│   │   └── fixture_2d_drafting.png # 2D blueprint image (auto-generated)
│   ├── src/
│   │   └── routes/
│   │       └── index.tsx          # Main CADAM dashboard page (React + Three.js)
│   ├── vite.config.ts             # Vite configuration
│   └── .env.local                 # Environment config (BASE_URL etc.)
│
├── env/                           # Python virtual environment
├── .env                           # API keys (GEMINI_API_KEY)
├── reprot.pdf                     # CADAM project documentation report
└── README.md                      # This file
```

---

## ⚙️ Prerequisites

### Python (Backend)
- Python 3.10+
- Virtual environment at `.\env\`

### Node.js (Frontend)
- Node.js 18+
- npm 9+

### API Keys
Create a `.env` file in the root directory:
```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```

---

## 🚀 Setup & Installation

### 1. Set Up Python Virtual Environment

```powershell
# Create virtual environment
python -m venv env

# Activate it
.\env\Scripts\activate

# Install all Python dependencies
pip install cadquery trimesh scipy matplotlib crewai langchain-google-genai python-dotenv
```

### 2. Install Frontend Dependencies

```powershell
cd CADAM-master
npm install
```

---

## 🔄 Running the Full Pipeline

### Step 1 — Run the CAD Pipeline (Python)

This converts your STEP file to STL, extracts geometric hook points, and runs the AI agents to plan the fixture layout.

```powershell
# From the project root (z:\project\ford\)
.\env\Scripts\python.exe code\main.py
```

**What happens:**
- Loads `dataset/cad/hood_assembly.stp` (or your configured STP file)
- Converts STEP → binary STL using OpenCASCADE/CadQuery
- Exports `CADAM-master/public/hood_mesh.stl` (~15MB binary STL)
- Extracts pin hole coordinates and rest surface locations
- Runs CrewAI agents (Gemini AI) to plan the fixture layout
- Writes `dataset/final_fixture_plan.json` with the planned units

> **To use a different CAD file**, edit the last line in `code/main.py`:
> ```python
> production_cad_asset = r"Z:\project\ford\your_folder\your_file.stp"
> ```

### Step 2 — Generate 2D Engineering Blueprint (Python)

```powershell
.\env\Scripts\python.exe code\generate_2d_drawing.py
```

**What happens:**
- Reads `dataset/final_fixture_plan.json` and `CADAM-master/public/hood_mesh.stl`
- Generates a 4-view engineering drafting sheet:
  - **View 1 (Top-left):** X-Y position matrix with hood contour + gage ring
  - **View 2 (Top-right):** X-Z elevation profile with riser heights + gage height
  - **View 3 (Bottom-left):** Parametric detail views of each fixture unit
  - **View 4 (Bottom-right):** Bill of Materials table
- Exports `CADAM-master/public/fixture_2d_drafting.png`

### Step 3 — Start the Frontend Dashboard

```powershell
cd CADAM-master
npm run dev
```

Open your browser at: **http://localhost:3000/cadam/**

---

## 🖥️ CADAM Dashboard Features

### Viewport 1 — BIW Checking Fixture (Full Assembly)
- **3D Hood Mesh**: Semi-transparent steel-blue hood panel from STL file
- **Green/Yellow Gage Frame**: Structural tube ring tracing the hood perimeter
- **Purple Sensor Balls**: Contact point indicators at key measurement locations
- **Blue Support Columns**: Structural pillars connecting the table to the gage frame
- **Red Steel Base Table**: Industrial fixture mounting table with legs
- Fully interactive: **rotate, zoom, pan** with mouse

### Viewport 2 — Isolated Tooling Units
- Shows the 4 individual fixture units (pins, clamps, rest blocks) in isolation
- Colored by unit type:
  - 🟡 **Yellow** — Rest Blocks
  - 🔵 **Blue** — Pneumatic Clamps
  - 🟠 **Gold** — Pin Reference Locators
- Displays riser heights and catalog part numbers

### Right Panel — Engineering Parameters
- Vehicle Program ID
- Unit-by-unit hardware stack details
- Catalog part IDs, riser heights, XYZ coordinates

### Lower Blueprint Panel — 2D Engineering Sheet
- SVG Schematic View of riser heights
- Compiled 2D engineering blueprint image (PNG)
- Production BOM table with hardware specs
- Export button to download the blueprint

### Upload New CAD File
- Click **"📤 Upload STP CAD"** in the header
- Upload any `.stp` or `.step` file
- The system will:
  1. Convert it to STL
  2. Run the AI fixture planner
  3. Regenerate the 2D blueprint
  4. Update both 3D viewports automatically

---

## 🤖 AI Agent Pipeline (CrewAI)

The `fixture_crew.py` module runs two specialized AI agents:

| Agent | Role |
|---|---|
| **Fixture Planner Agent** | Analyzes CAD coordinates and selects optimal fixture unit types and positions |
| **Clash Analyst Agent** | Validates the plan for collisions and clearance, rejects invalid configurations |

Both agents use **Google Gemini** (`gemini/gemini-2.5-flash`) via the `langchain-google-genai` integration.

The output is a validated JSON fixture plan:

```json
{
  "program_id": "FORD_U717",
  "units": [
    {
      "unit_type": "pin_unit",
      "target_xyz": [-110.207, -161.128, -724.884],
      "riser_height": 434.11,
      "catalog_part": "AHP_34567890"
    },
    ...
  ]
}
```

---

## 📐 2D Blueprint Views

The 2D engineering sheet follows **ANSI D-size engineering drawing standards** and includes:

| View | Description |
|---|---|
| **X-Y Position Matrix** | Top-down layout showing gage ring width/depth dimensions |
| **X-Z Elevation Profile** | Side view showing total gage height and pillar heights |
| **Parametric Unit Details** | Scaled technical drawings of each fixture unit with annotations |
| **BOM Table** | Complete parts list with catalog IDs and riser heights |

---

## 🔧 Troubleshooting

### STL file too large / Three.js error
The binary STL export from `mesh_parser.py` produces a compact binary STL. If you encounter a `RangeError: Invalid typed array length`, ensure `trimesh` is used for export (not raw CadQuery ASCII STL):
```python
mesh.export(public_stl_path, file_type='stl')  # binary by default
```

### CrewAI emoji encoding error on Windows
The `charmap codec` error for emoji characters in CrewAI logs is harmless — it only affects log output, not the agent results. The pipeline still succeeds.

### Vite port conflict
If port 3000 is in use, Vite automatically tries 3001, 3002, etc. Check the terminal output for the actual URL.

### GEMINI_API_KEY not found
Make sure `.env` is in the project root (`z:\project\ford\`) and contains:
```
GEMINI_API_KEY=AIza...
```

---

## 📊 Sample Output Metrics

From the Ford Hood Assembly (`hood_assembly.stp`):

| Metric | Value |
|---|---|
| Hood Width (X) | ~951 mm |
| Hood Depth (Y/Z mapped) | ~488 mm |
| Gage Ring Width | ~979 mm |
| Gage Ring Depth | ~516 mm |
| Gage Total Height | ~394 mm |
| Number of Fixture Units | 3–4 |
| STL File Size (binary) | ~15 MB |
| Blueprint Resolution | 150 DPI, 18×12 inches |

---

## 👷 Credits

- **Designed By:** Ford BIW Auto-Design Agent
- **Manufacturing Facility:** Rajapalayam Cell Workspace
- **AI Engine:** Google Gemini via CrewAI
- **3D Engine:** Three.js r170+
- **CAD Backend:** OpenCASCADE via CadQuery + trimesh

---

## 📄 License

This project is developed for internal Ford automotive tooling automation. All CAD data, fixture designs, and AI outputs are proprietary to the manufacturing program.

---

*CADAM v1.0 — Automated BIW Fixture Design Matrix*
