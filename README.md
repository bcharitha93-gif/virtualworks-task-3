# Coffee Rating

A voting app where anyone can vote for their favourite coffee. Votes are saved in a database, and the leading coffee is shown at the top.

![Screenshot](screenshot.png)

## Built with
Python, Flask, SQLite, HTML, CSS, JavaScript (fetch)

## Run it on your computer
Requirements: Python 3.10 or newer.

Windows (PowerShell):
```
cd starter
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```
Open http://127.0.0.1:5000

## API
| Method | Path | What it does |
|---|---|---|
| GET | `/items` | All coffees with their votes |
| POST | `/items/<id>/vote` | Add one vote; 404 if the id does not exist |

## How I tested it
With the server running, I ran `python check_votes.py` in another terminal: 7 passed, 0 failed.
After a restart, `python check_votes.py --after-restart`: 2 passed, 0 failed.

## Project structure
```
starter/app.py      Flask server and API routes
starter/schema.sql  Database table and coffees
starter/static/     index.html, app.js, style.css
```

## What I learned
Updating the count with one SQL statement (`votes = votes + 1`) means fast clicks are not lost.

## Credits
Starter files and coffee icons by VirtualWorks.