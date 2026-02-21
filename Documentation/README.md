Custom Itineraries for Your Next Journey
========================================

Overview
--------
This project is a Streamlit web app that generates custom travel itineraries using Google Generative AI. Users enter a destination and trip length, and the app produces a detailed itinerary.

Key Features
------------
- Streamlit UI for quick input and results
- Google Generative AI for itinerary generation
- Simple local setup with a requirements.txt

Tech Stack
----------
- Python 3.9+
- Streamlit
- google-generativeai (Google Generative AI SDK)

Quick Start
-----------
1) Open a terminal at the project root.
2) Create and activate a virtual environment:

	python -m venv .venv
	.venv\Scripts\activate

3) Install dependencies:

	pip install -r "Executable file\requirements.txt"

4) Configure your API key (recommended):

	setx GOOGLE_API_KEY "YOUR_KEY_HERE"

5) Run the app:

	streamlit run "Executable file\travel.py"

Configuration
-------------
The app requires a Google Generative AI API key. You can:

- Use the environment variable GOOGLE_API_KEY (recommended)
- Or set the key directly inside travel.py (not recommended for shared/public code)

Project Structure
-----------------
- Executable file/: runnable Streamlit app and dependencies
- Documentation/: extended project documentation
- README.MD: project overview and quick start

Security Notes
--------------
- Do not commit real API keys to version control.
- Prefer environment variables for secrets.

License
-------
No license file is included. Add a LICENSE file if you plan to distribute this project.

Contact
-------
For issues or improvements, open a ticket or discussion in the repository.
