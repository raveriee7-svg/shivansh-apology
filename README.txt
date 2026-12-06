# Shivansh ke liye — Python Flask website

## Run it on your computer
1. Install Python 3.
2. Open a terminal in this folder.
3. Run: `pip install -r requirements.txt`
4. Run: `python app.py`
5. Open `http://127.0.0.1:5000` in your browser.

## Put it online
This is a real Python Flask app. To make a public link, deploy this folder to a Python host such as Render:
- Create a new Web Service and connect a GitHub repository containing these files.
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app`
- Add `gunicorn` to requirements.txt before deploying.

The HTML page is in `templates/index.html`. You can edit the message and design there.
