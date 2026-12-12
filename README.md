# ISS Overhead Notifier

A Python project that checks whether the International Space Station (ISS) is near a set of saved locations and, when it is dark there, emails the listed contact.

Started as a project in the "100 Days of Python" course (day 33) and extended afterwards. It was built as a hands-on exercise in working with web APIs, CSV data, time zones, and email delivery in Python.

## How it works

1. Reads contacts and their cities from `recipients.csv`.
2. Looks up each city's coordinates and time zone with the Open-Meteo Geocoding API.
3. Retrieves dawn and dusk times for each location.
4. Checks the ISS's current coordinates every 10 seconds.
5. Sends an email when the ISS is within 5 degrees of a location in both latitude and longitude and it is dark there.

The location check is a simple approximation; it does not calculate the ISS's exact visibility or path overhead.

## Requirements

- Python 3.12 or newer
- Internet access
- A Gmail account with an app password for sending email

## Setup

1. Install the required packages:
   ```bash
   python -m pip install -r requirements.txt
   ```
2. Create your settings file: copy `.env.example` and name the copy `.env`
   (`cp .env.example .env`), then replace the example values with your own
   Gmail address and Gmail app password.
3. Create your recipients list: copy `recipients.example.csv` and name the
   copy `recipients.csv` (`cp recipients.example.csv recipients.csv`), then
   replace the example rows with your own contacts.

The recipients file needs these column headers:

```csv
name,city,email
Example Person,London,person@example.com
```

Add one row per contact. Use real recipient addresses only when you have permission to contact them.

`.env` and `recipients.csv` are listed in `.gitignore`. Never commit them, or any real credentials or contact details, to a public repository.

## Run

From this folder, run:

```bash
python main.py
```

The program keeps running and checks again every 10 seconds. Stop it with `Ctrl+C`.

## APIs and libraries

- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) — city coordinates and time zones
- [Sunrise-Sunset API](https://sunrise-sunset.org/api) — dawn and dusk times
- [Where the ISS at? (WTIA) REST API](https://api.wheretheiss.at/v1/satellites/25544) — current ISS coordinates
- Python `smtplib`, `datetime`, and `zoneinfo`; [`pandas`](https://pandas.pydata.org/), [`requests`](https://requests.readthedocs.io/) and [`python-dotenv`](https://pypi.org/project/python-dotenv/)

## Notes

- The script requires the APIs to be reachable and a valid Gmail app password.
- Notifications are sent whenever the conditions match during a check; the script does not suppress repeated notifications.
- This is a learning project, not a precision satellite-tracking or production notification service.