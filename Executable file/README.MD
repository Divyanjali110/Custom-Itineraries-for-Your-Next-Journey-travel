# Travel Itinerary Generator (Executable)

## Overview

This folder contains the Streamlit app that generates a travel itinerary using Google Generative AI.

## Features

- Simple Streamlit UI to collect destination, days, and nights.
- Calls Google Generative AI to produce a detailed itinerary.
- Displays results in the app.

## Requirements

- Python 3.9+ recommended
- Packages:
  - streamlit
  - google-generativeai

## Installation

1. Create and activate a virtual environment:

   python -m venv .venv
   .venv\Scripts\activate

2. Install dependencies:

   pip install -r requirements.txt

## API Key Setup

The app requires a Google Generative AI API key.

Option A (recommended): environment variable

- Set the key in your terminal:

  setx GOOGLE_API_KEY "YOUR_KEY_HERE"

- Reopen the terminal so the variable is available.

Option B (not recommended): hard-code in the file

- Edit travel.py and set the API key constant directly.
- Note: this is insecure for shared or public code.

## Running the App

From this folder, run:

streamlit run "d:\Smartintern\Custom Itineraries for Your Next Journey\Executable file\travel.py"

Then open the local URL shown in the terminal.

## Troubleshooting

- Import errors for streamlit or google.generativeai:
  - Ensure the venv is activated and dependencies are installed.
- Model name errors:
  - Try a different model (for example, gemini-1.5-flash) if your account does not allow the selected model.

## Project Structure

- travel.py: Streamlit app and model call.
- requirements.txt: Python dependencies.

## Security Note

Do not commit real API keys to version control.
