# SnapClass Landing Page

A responsive, Flask-powered landing page for **SnapClass**, an AI-assisted classroom attendance system. The website introduces the platform, highlights its key capabilities, and guides visitors to the separate SnapClass attendance application.

- **Live landing page:** [SnapClass website](https://snap-class-landing-page-coral-eight.vercel.app/)
- **Live attendance application:** [Open SnapClass](https://snapclass-riad.streamlit.app/)
- **Landing page source code:** [SnapClass-LandingPage](https://github.com/AH-Riad/SnapClass-LandingPage)
- **Attendance application source code:** [AI-Attendance-System](https://github.com/AH-Riad/AI-Attendance-System)

> This repository contains the public-facing landing page. The attendance application's face recognition, voice processing, and data-management backend are maintained separately.

## Overview

The landing page is built with Flask, HTML, CSS, and vanilla JavaScript. Flask serves the page using a Jinja template, while the static directory contains the stylesheets, scripts, logos, and product screenshots.

### Sections and features

- **Hero section** introducing SnapClass with a direct link to the attendance application.
- **Feature overview** presenting AI face analysis, sequential voice identification, and QR-based student enrollment.
- **Teacher journey** explaining the teacher workflow, from login and course management to attendance and records.
- **Student journey** showing enrollment, biometric registration, and the student dashboard.
- **Technology stack** highlighting the technologies behind the attendance platform.
- **Responsive layout** with styles for desktop, tablet, and mobile screen sizes.
- **Scroll-reveal interactions** that animate feature cards and workflow steps as they enter the viewport.

## Technology stack

| Technology | Purpose |
|---|---|
| Python | Application runtime |
| Flask | Web server and route handling |
| Jinja | HTML templating |
| HTML5 | Page structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Scroll-based reveal interactions |

The stylesheet uses the **Outfit** and **Climate Crisis** fonts from Google Fonts.

## Project structure

```text
SnapClass-LandingPage/
├── app.py
├── requirements.txt
├── vercel.json
├── templates/
│   └── index.html
└── static/
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── script.js
    ├── fonts/
    └── img/
        ├── logo.png
        ├── app_logo.png
        └── demo/
            └── (SnapClass screenshots)
```

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/AH-Riad/SnapClass-LandingPage.git
cd SnapClass-LandingPage
```

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start the Flask server

Run the application directly:

```bash
python app.py
```

The app runs at:

```text
http://127.0.0.1:5002
```

Alternatively, start it with Flask's development CLI:

```bash
python -m flask --app app run --debug
```

The CLI command uses Flask's default local port, **5000**. Keep the terminal open while developing, then refresh the browser after making changes.

## Deployment

The repository includes a `vercel.json` configuration for deploying the Flask application with Vercel's Python runtime.

1. Push the project to GitHub.
2. Import the `AH-Riad/SnapClass-LandingPage` repository into Vercel.
3. Deploy using the repository's existing configuration.
4. Open the deployment URL provided by Vercel.

## Related project

The landing page links to the separate SnapClass attendance application:

**[Open SnapClass AI Attendance](https://snapclass-riad.streamlit.app/)**

---

Built to present SnapClass and make its classroom attendance workflow easier to explore.
