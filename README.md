# Courier and Parcel Tracking Management System

A beginner-friendly, menu-driven courier office application built with Python's
standard library, with an optional Flask web dashboard. It stores senders,
receivers, parcels, delivery agents, and tracking history in separate JSON files.

## Project files

- `main.py` runs the terminal menu.
- `app.py` runs the Flask login page, responsive management dashboard, and JSON API.
- `models/` defines the sender, receiver, parcel, agent, and office classes.
- `services/` contains parcel workflow, tracking history, and reports.
- `utils/file_handler.py` loads and saves JSON data; `utils/validators.py`
  checks phone numbers and required numeric/text inputs.
- `templates/` contains separate pages for the dashboard, contacts, booking,
  agents, parcel management, tracking, status updates, reports, and login.
- `static/css/style.css` and `static/js/app.js` provide responsive styling and
  browser interactions.
- `data/` contains the five persistent JSON data files. They start empty and
  are updated as the application is used.
- `tests/` contains automated business logic and Flask API tests using `unittest`.
- `requirements.txt` lists Flask, the only external dependency.

## Run the web application in VS Code

1. Open the `courier_management_system` folder in VS Code.
2. Open **Terminal → New Terminal**.
3. Run `python --version` and make sure Python 3.8 or later is available.
4. Install Flask with `python -m pip install -r requirements.txt`.
5. Start the website with `python app.py`.
6. Open `http://127.0.0.1:5000` in your browser.
7. Demo login: username `admin`, password `courier123`.
8. Run the tests with `python -m unittest discover -s tests -v`.

The original terminal interface remains available with `python main.py`. Flask
and a database are not needed to use that terminal interface.

The demo credentials are intended only for local project demonstration. Before
using this app outside a trusted local environment, set `COURIER_ADMIN_USERNAME`,
`COURIER_ADMIN_PASSWORD`, and `COURIER_SECRET_KEY` to private values. The Flask
app and terminal app use the same `data/` JSON files by default. You can set
`COURIER_DATA_DIR` to use a different data folder.

## How it works

Create a sender and receiver before booking a parcel. The system generates
unique IDs, then calculates the charge using:

`50 + (weight in kg × 20) + (distance in km × 2)`

Parcel status follows `Booked → Dispatched → Out for Delivery → Delivered`.
Cancellation is allowed only while a parcel is Booked. Every booking and status
change is timestamped in `data/tracking_history.json`. JSON data remains in the
project folder between runs; keep that folder to retain records.
