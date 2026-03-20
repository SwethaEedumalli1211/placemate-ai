# PlaceMate AI

PlaceMate AI is a student placement prediction suite with a FastAPI backend, a static frontend, and resume analysis features.

Live site: [https://placemate-ai.onrender.com/](https://placemate-ai.onrender.com/)

## Features

- Placement probability prediction
- ATS resume analysis
- Career roadmap guidance
- Student progress tracking UI

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: FastAPI, Uvicorn
- ML: XGBoost, scikit-learn, pandas, joblib
- Document parsing: pypdf, docx2txt
- Hosting: Render

## Run Locally

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Start the app:

```bash
python main.py
```

3. Open:

```text
http://localhost:10000
```

## Deploy on Render

This repository already includes [`render.yaml`](render.yaml), so Render can deploy it as a web service and provide a stable public URL.

1. Push the latest code to GitHub:

```bash
git add .
git commit -m "Prepare app for Render deployment"
git push origin master
```

2. In [Render](https://render.com/):
- Create a new `Web Service`
- Select the GitHub repository `placemate-ai`
- Confirm the detected settings from `render.yaml`
- Deploy

3. After deployment, Render will give you a permanent URL similar to:

```text
https://placemate-ai.onrender.com
```

4. Optional:
- Add a custom domain in the Render service settings

## Project Structure

```text
student_placement_full_project/
|-- main.py
|-- index.html
|-- styles.css
|-- script.js
|-- app.py
|-- data.json
|-- xgboost_placement_model.pkl
|-- preprocessor.pkl
`-- render.yaml
```
