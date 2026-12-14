## Overview

SigNify is a lightweight, real-time sign language translator that recognizes sign gestures and makes them easy to process and integrate into other applications.

## Deployment

Deployed on Streamlit. Check it live [here](https://signify-app-5s4ucnpnem9ufznhyutsug.streamlit.app/) .  

## Features

- Python-based implementation
- Aimed at being lightweight
- Accuracy Score
- Speech Synthesis
- Simple setup and development workflow

## Requirements

- Python 3.8 or newer
- `pip`

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd SigNify
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements-local.txt
```

If the project does not provide a `requirements-local.txt` file yet, install your project's dependencies directly with `pip`.

## Usage

Run the application's entry point from the project root:

```bash
python main.py
```

Adjust the command if the project uses a different entry-point filename or provides a command-line interface.

## Project Structure

```text
SigNify/
├── .venv/                    # Local virtual environment
├── README.MD                 # Project documentation
├── requirements-local.txt    # Python dependencies, if used
└── collect_data.py           # Collect custom data
└── train_model.py            # Train the model using custom data
└── translator_app_cli        # Run the translator app
└── main.py                   # Application entry point, if used
```

## Development

After activating the virtual environment, use an appropriate Python editor or IDE and run the application locally. Add dependencies as needed:

```bash
pip install <package-name>
pip freeze > requirements.txt
```
