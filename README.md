# Learn Sanskrit

A web app for beginners to learn Sanskrit through short, game-style lessons, with an on-screen Devanagari keyboard, spoken pronunciation for every question, a weekly progress chart, and a community forum.

Built by [Suharsha Harish](https://github.com/SuharshaHarish) and [Rohit Bhandari](https://github.com/Rohit-Bhandari) as a college project at UVCE, Bengaluru (Dec 2019 – Jun 2021).

![Home page](docs/screenshots/home.png)

| Picture-choice question | Typing on the Devanagari keyboard |
|---|---|
| ![Picture-choice question](docs/screenshots/select-question.png) | ![On-screen Devanagari keyboard](docs/screenshots/devanagari-keyboard.png) |
| **Sentence building** | **Profile and weekly progress** |
| ![Sentence-building question](docs/screenshots/sentence-building.png) | ![Profile with weekly progress chart](docs/screenshots/profile-progress.png) |

## Features

- **Lessons and quizzes:** lessons unlock in order, and each lesson mixes three question types:
  - *Picture choice:* pick the right answer from four illustrated options.
  - *Typing:* type the answer on the built-in on-screen Devanagari keyboard.
  - *Sentence building:* tap word tiles in the right order to build the translation.

  Answers are checked in the browser, a progress bar tracks the lesson, and completed lessons are saved per user.
- **Pronunciation audio:** every question can be heard aloud. Audio is generated with Google Text-to-Speech (gTTS) the first time it's requested, then stored and reused.
- **Progress tracking:** the profile page charts lessons completed per day over the last 7 days, and users can upload a profile picture.
- **Accounts:** registration with email activation (token-based activation link), login and logout. Lessons and the forum require login.
- **Community forum:** create and edit posts and comment on others' posts.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, Django 3.2 (apps: `sanskrit`, `accounts`, `forums`) |
| Frontend | Django templates, Bootstrap 4, jQuery, vanilla JS (on-screen keyboard, answer checking), CSS bar chart for weekly progress |
| Audio | gTTS (Google Text-to-Speech) |
| Data | PostgreSQL in production; SQLite for local development |
| Media and static files | AWS S3 via `django-storages` in production; local files in development |
| Deployment | Heroku (`Procfile`, gunicorn) |

## Project structure

```
learn_sanskrit/          settings, root URLs, login-required and lesson-order middleware
sanskrit/                lessons, questions, answers, audio, user progress, profile page
sanskrit/fixtures/       lesson content (lessons, questions, answer choices)
accounts/                registration, email activation, login/logout, profile picture
forums/                  forum posts and comments
media/                   lesson images and audio
docs/screenshots/        screenshots used in this README
```

## Run locally

Requires Python 3.10 (Django 3.2 doesn't support newer versions). No cloud accounts are needed: without a `.env` file the app uses SQLite, serves media from `media/`, and prints activation emails to the console.

```bash
git clone https://github.com/Rohit-Bhandari/LearnSanskrit.git
cd LearnSanskrit
python3.10 -m venv venv
source venv/bin/activate              # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata lessons     # loads the 4 lessons and their questions
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/learn-sanskrit/home/ and log in. Lessons and questions can be edited in the Django admin at `/admin/`.

For production settings (PostgreSQL, SMTP, S3), copy `.env.example` to `.env` and fill it in. `.env` is git-ignored.

## Who did what

- **Suharsha Harish:** Django backend and data model (lessons, questions, progress, accounts, forums), email activation, gTTS audio, S3 and Heroku deployment.
- **Rohit Bhandari:** frontend and UI: home page and slider, lesson and question styling (including the sentence-building word tiles), forum list and detail pages, registration form, profile page, footer.

The full commit history from the original repository ([SuharshaHarish/learn-sanskrit-new](https://github.com/SuharshaHarish/learn-sanskrit-new)) is kept here. Before publishing, credentials, the development database (which held user accounts) and user-uploaded photos were removed from the history.

## Status

This was a college project and is no longer actively developed. In 2026 it was updated so it runs locally without the original hosted database and S3 bucket.
