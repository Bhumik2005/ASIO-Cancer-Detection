# ASIO: AI-Enabled Secured Healthcare Service Optimization

[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB.svg)](https://reactjs.org/)
[![Flask](https://img.shields.io/badge/Backend-Flask-000000.svg)](https://flask.palletsprojects.com/)
[![Deployment](https://img.shields.io/badge/Deployed-Render-46E3B7.svg)](https://render.com/)

**ASIO** is a multi-modal, explainable clinical decision support web framework built for early leukemia and blood malignancy risk assessment. By unifying quantitative Complete Blood Count (CBC) laboratory metrics, unstructured physician consultation notes, and microscopic peripheral blood smear imagery into a single interactive dashboard, ASIO eliminates diagnostic silos and provides transparent, AI-driven risk stratification.

---

## Key Features & Architecture

ASIO is engineered around a **30% Core Tabular Pipeline** paired with a **70% Modular AI/ML Expansion**:

### 1. Core Lab Pipeline (30% Scope)
* **CBC Report Parser:** Extracts numeric hematological parameters (WBC, Platelets, Hemoglobin, Hematocrit, MCV, MCH, MCHC, RDW, Lymphocytes, Monocytes, Eosinophils) from unstructured report text.
* **Unit Standardization:** Normalizes disparate lab measurement units against standard adult clinical reference ranges.
* **Tabular Risk Classifier:** Utilizes a Scikit-Learn Random Forest classifier to evaluate normalized blood count vectors and establish a baseline malignancy risk tier.

### 2. Modular AI Expansion (70% Scope)
* **Microscope Smear Scanner (+30%):** Integrates a **ResNet50** deep learning vision model to analyze stained peripheral blood smear images, identifying cellular deformities and counting malignant lymphoblasts.
* **Clinical Notes Reader (+20%):** Uses **BioBERT** (domain-specific biomedical NLP transformer) to parse unstructured doctor notes and extract key clinical symptoms (e.g., persistent fatigue, recurrent fever, petechiae, splenomegaly).
* **Multi-Modal Fusion Engine (+10%):** Dynamically combines available modality probabilities ($p_m$) using a weighted fusion algorithm into a unified composite risk score ($R$) mapped to **Low**, **Moderate**, or **High** risk tiers.
* **Explainable AI / SHAP Layer (+10%):** Generates **SHAP (SHapley Additive exPlanations)** feature-attribution charts so clinicians can visually inspect which specific lab values or symptoms drove the prediction.

---

## Tech Stack

* **Frontend:** React.js (Vite), Tailwind CSS / Custom CSS, interactive drag-and-drop file upload zones, and visual attribution charts.
* **Backend:** Flask (Python 3.10), RESTful API architecture, Pandas, NumPy, Scikit-Learn, PyTorch, HuggingFace Transformers, and SHAP.
* **Cloud Hosting & Optimization:** Deployed on **Render** (512 MB RAM Free Tier) featuring a **Dynamic Resource Fallback Mode** that prevents Out-Of-Memory (OOM) crashes under constrained memory ceilings while maintaining full API schema compatibility.

---

## Project Structure

```text
ASIO/
├── app.py                     # Main Flask application entry point & static file server
├── requirements.txt           # Python backend dependencies
├── routes/
│   └── analyze.py             # REST API route handlers (/api/v1/analyze_*)
├── models/
│   ├── cbc_parser.py          # Regex CBC text extraction & unit normalization
│   ├── tabular_classifier.py  # Scikit-learn baseline risk classifier
│   ├── image_scanner.py       # ResNet50 smear image processing & blast cell counter
│   ├── notes_reader.py        # BioBERT clinical entity & symptom extractor
│   ├── fusion_engine.py       # Multi-modal probability weighting & tier mapping
│   └── explainability.py      # SHAP feature attribution generator
├── utils/
│   └── fallback.py            # 512 MB RAM resource-aware execution fallback handler
└── frontend/                  # React + Vite source code
    ├── package.json
    └── src/
        └── App.jsx            # Main dashboard UI, dropzones, and SHAP visualizations
```

---

## Local Installation & Setup

### Prerequisites
* Python 3.10+
* Node.js (v18+) and `npm`

### 1. Backend Setup (Flask)
Clone the repository and navigate to the project root:
```bash
git clone https://github.com/your-username/ASIO.git
cd ASIO
```

Create and activate a Python virtual environment:
```bash
# On Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

Install dependencies and start the Flask server:
```bash
pip install -r requirements.txt
python app.py
```
The backend API will run locally at `http://127.0.0.1:5000`.

### 2. Frontend Setup (React + Vite)
Open a second terminal window, navigate to the frontend directory, and start the development server:
```bash
cd frontend
npm install
npm run dev
```
Access the interactive dashboard in your browser at `http://localhost:5173`.

*(Note: For production deployment, compile the frontend via `npm run build` to generate the `dist/` directory, which Flask serves automatically).*

---

## API Endpoints & Schema

### `POST /api/v1/analyze_blood_report`
Accepts raw CBC text and/or physician consultation notes.

### `POST /api/v1/analyze_cell_image`
Accepts `multipart/form-data` containing a stained peripheral blood smear image (`.jpg`, `.png`).

#### Sample JSON Response
```json
{
  "status": 200,
  "risk_tier": "High",
  "confidence": 0.892,
  "modality_scores": {
    "cbc": 0.85,
    "image": 0.92,
    "notes": 0.88
  },
  "shap_attributions": [
    {"feature": "WBC Count", "value": 0.42},
    {"feature": "Lymphoblast Presence", "value": 0.38},
    {"feature": "Petechiae Reported", "value": 0.12}
  ]
}
```

---

## Team & Acknowledgments

* **Project Group:** Group F31 — Department of Computer Science & Engineering, School of Engineering & Technology, Pimpri Chinchwad University (PCU), Pune
* **Team Members:** Bhumik Kumta, Arnav Sadani, Manish Mamgai, Vinay Sancheti
* **Project Guide:** Dr. Abhijit Banubakode

---

## Disclaimer
*ASIO is an academic research prototype developed for clinical decision support exploration. It is not a certified medical device and should not be used as a standalone diagnostic tool without qualified hematological and clinical verification.*
