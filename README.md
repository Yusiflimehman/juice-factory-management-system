# Juice Factory Management System

A starting point for a Flask-based juice factory management platform.

## Requirements

- Python 3.9 or newer
- pip

## Installation

From the project directory, create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux, use `source .venv/bin/activate` instead. Then install the dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the application

From the project directory, with the virtual environment activated, run:

```bash
flask run
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000).

## Project materials

The existing presentation, `Meyve_siresi_istehsal_prosesi.pptx`, describes the factory and its production process. The interactive factory layout is in `juice-plant-floor-plan.html`. Both remain in the project root in their original form; the layout can be integrated into the Flask app later. The `docs/` and `data/` directories are reserved for future project documentation and data.
