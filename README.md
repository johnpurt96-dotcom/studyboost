# StudyBoost

A responsive educational learning platform built as a static site. It includes an academy with Grade 1–12 learning paths and SAT Math/Reading, interactive sample lessons and quizzes, flashcards, a local study planner, and a student progress dashboard.

## Run locally

Open `index.html` in a browser, or serve this directory with any static web server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages

In the repository settings, enable GitHub Pages and deploy from the `main` branch root. The root `index.html` is the site entry point; no build step or external runtime is required.

Study plans and lesson progress are stored in the visitor's browser with `localStorage`. The homework helper is an unconnected interface preview and does not send prompts to an AI service.