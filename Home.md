# Welcome to the software-development-lessons wiki!

This wiki describes how to build and serve this repository as a website.

# Build and Serve Site

## Locally

To test building and serving this site locally, use the following:

```bash
python -m venv venv
# On Windows
.\venv\Scripts\activate
# On Linux/Mac
source ./venv/bin/activate

pip install -r requirements

mkdocs serve
```

View the served site at http://localhost:8000/

## GitHub Pages

To publish as a website to GitHub pages:

### 1. Build and deploy to `gh-pages` branch

`mkdocs` has a command to build the site and push it to a `gh-pages` branch.

```bash
mkdocs gh-deploy
```

### 2. Configure Pages to use `gh-pages` branch

In the GitHub project settings, under **Build and deployment**, select:

- Source: Deploy from a branch
- Branch: gh-pages /(root)

