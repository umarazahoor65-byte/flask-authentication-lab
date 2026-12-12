# Flask API with Basic Authentication

## Purpose
A learning project that protects Flask routes with HTTP Basic
Authentication and reads credentials from environment variables.

## Endpoints
- / : welcome message (protected)
- /records : records as JSON (protected)
- /status : authentication status (protected)

## Requirements
- Python 3
- Flask

## How to run
1. python3 -m venv venv
2. source venv/bin/activate
3. pip install Flask
4. Set APP_USERNAME and APP_PASSWORD with export
5. python lab7_app.py

For testing only. Use HTTPS in a real deployment.
