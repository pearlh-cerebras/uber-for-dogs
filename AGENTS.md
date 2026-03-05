# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML/CSS/JS project ("Uber for Dogs") with zero dependencies — no package manager, no build step, no backend.

### Running the app

Serve the site from the `uber-for-dogs/` directory:

```
python3 -m http.server 8000 --directory uber-for-dogs
```

Then open `http://localhost:8000` in Chrome.

### Lint / Test / Build

There are no linters, test frameworks, or build tools configured. The entire product is a single `uber-for-dogs/index.html` file.
