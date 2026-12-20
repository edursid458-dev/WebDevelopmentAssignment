# WebDevelopmentAssignment

This repository contains the Git and GitHub practical work for the Full Stack Development assignment.

## Live GitHub Pages URL

https://edursid458-dev.github.io/WebDevelopmentAssignment/

## Student details

- Name: SIDHIT
- UID: 23BCS11531
- University: Chandigarh University
- Degree: Bachelor of Engineering (B.E.)
- Branch: Computer Science & Engineering
- Semester: 8th Semester - Section L
- Subject: Full Stack Development (23CSH-309)

## Contents

- `index.html` - academic assignment webpage introducing the student, learning objectives, technologies covered and assignment scope.
- `README.md` - repository documentation and GitHub Pages link.

## How to view

Open the live GitHub Pages URL above, or open `index.html` directly in a browser.

To run locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Technologies covered

HTML5, CSS3, UNIX shell commands, Git, GitHub and GitHub Pages.

## Git/GitHub commands actually used

```bash
# Initialize the local repository
git init

# Check repository status
git status --short --branch

# Stage the HTML file
git add index.html

# Create the first local commit
git -c user.name="Sidhit" -c user.email="edursid458-dev@users.noreply.github.com" commit -m "Add basic HTML webpage"

# Create the public GitHub repository, add the origin remote and push the first commit
gh repo create WebDevelopmentAssignment --public --source=. --remote=origin --push

# Later updates: stage, commit and push normally
git add index.html
git -c user.name="Sidhit" -c user.email="edursid458-dev@users.noreply.github.com" commit -m "Update assignment webpage"
git push

# Add documentation and push
git add README.md
git -c user.name="Sidhit" -c user.email="edursid458-dev@users.noreply.github.com" commit -m "Add repository README"
git push

# Improve the academic webpage and push
git add index.html
git -c user.name="Sidhit" -c user.email="edursid458-dev@users.noreply.github.com" commit -m "Improve assignment webpage content and styling"
git push

# Add the GitHub Pages link and assignment details, then push
git add README.md
git -c user.name="Sidhit" -c user.email="edursid458-dev@users.noreply.github.com" commit -m "Add GitHub Pages link and assignment details"
git push

# Enable GitHub Pages from the main branch root
gh api repos/edursid458-dev/WebDevelopmentAssignment/pages -X POST --input -
# input JSON: {"source":{"branch":"main","path":"/"}}
```

Note: `gh repo create --public --source=. --remote=origin --push` is a GitHub CLI command. It combines public repository creation, `origin` remote configuration and the initial push in one step, so separate `git remote add` and first `git push -u origin main` commands were not required for this repository.

Additional README and evidence updates were committed with the same `git add`, `git commit` and `git push` workflow. See the commit history for the exact messages and dates.
