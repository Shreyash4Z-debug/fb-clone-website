# fb-clone-website

A responsive front-end clone of a social media home page, built with HTML, CSS and JavaScript. I built it to practice web layout and to learn Git and GitHub workflows (branches, merges, and pull requests) on a real project.

> **Disclaimer:** This is an educational project. It is not affiliated with, endorsed by, or connected to Meta or Facebook. All logos and trademarks belong to their respective owners.

## Table of contents

- [Demo](#demo)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [How I used Git in this project](#how-i-used-git-in-this-project)
- [What I learned](#what-i-learned)
- [Challenges and fixes](#challenges-and-fixes)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)

## Demo

- **Live site:** [add your GitHub Pages link here]
- **Screenshots:**

| Login page | Home feed | Mobile view |
|---|---|---|
| ![Login](screenshots/login.png) | ![Feed](screenshots/feed.png) | ![Mobile](screenshots/mobile.png) |

## Features

- Login and sign-up page with form layout and validation
- Home page with a top navigation bar, sidebar, and a scrolling feed
- Post cards with images, text, and like and comment buttons
- Responsive layout that adapts to desktop, tablet, and phone screens
- Clean, reusable CSS with consistent colors and spacing
- Hover and focus states for buttons and links

## Tech stack

| Area | Tools |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (Flexbox, Grid, media queries) |
| Behavior | Vanilla JavaScript |
| Version control | Git and GitHub |
| Hosting | GitHub Pages |

## Project structure

```
fb-clone-website/
├── index.html          # Login page
├── home.html           # Main feed page
├── css/
│   ├── style.css       # Global styles
│   └── responsive.css  # Media queries
├── js/
│   └── script.js       # Form checks and interactions
├── assets/
│   ├── images/
│   └── icons/
├── screenshots/
├── .gitignore
└── README.md
```

## Getting started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge)
- Git installed on your computer
- Optional: VS Code with the Live Server extension

### Run it locally

```bash
# 1. Clone the repository
git clone git@github.com:<your-username>/fb-clone-website.git

# 2. Go into the project folder
cd fb-clone-website

# 3. Open the site
# Option A: double-click index.html
# Option B: use VS Code, right-click index.html and choose "Open with Live Server"
```

No build step or dependencies are needed.

## How I used Git in this project

I used this project to practice a real Git workflow instead of committing everything to one branch.

- **Branches:** each feature (navbar, feed, responsive layout) was built on its own branch, such as `ui` or `feature/navbar`.
- **Merging:** finished branches were merged into `master`, and the merged branches were then deleted with `git branch -d`.
- **`.gitignore`:** used to keep build folders and system files out of the repo.
- **`.gitkeep`:** used to track empty folders such as `assets/images`.
- **Commit messages:** short and specific, for example `Added navbar and container`.
- **Next:** pull requests, merge conflicts, and tagged releases.

Useful commands from this project:

```bash
git switch -c feature/navbar     # create and switch to a new branch
git add .                        # stage changes
git commit -m "Added navbar"     # save a commit
git switch master                # go back to master
git merge feature/navbar         # merge the feature in
git branch -d feature/navbar     # delete the merged branch
git log --oneline --graph        # view history as a graph
```

## What I learned

- How to structure a multi-page site and keep CSS organized
- Layouts with Flexbox and Grid, and making them responsive with media queries
- Why consistent spacing, colors, and naming make CSS easier to maintain
- How branches keep unfinished work away from stable code
- How the working directory, staging area, and repository fit together
- Why README files and clear commit history matter for a portfolio

## Challenges and fixes

| Challenge | What happened | Fix |
|---|---|---|
| Folder name typo | A folder named `assests` was committed | Renamed it to `assets` and updated the links |
| Empty folders not tracked | Git ignores empty directories | Added a `.gitkeep` file inside each one |
| Wrong branch commands | `git switch` with no branch name gave an error | Pass the branch name: `git switch <branch>` |
| Layout breaking on phones | Fixed widths overflowed small screens | Used relative units and media queries |

## Roadmap

- [x] Login page
- [x] Home page layout
- [x] Responsive design
- [ ] Add a dark mode toggle
- [ ] Make like and comment buttons interactive
- [ ] Store posts in the browser with localStorage
- [ ] Add accessibility improvements (alt text, keyboard navigation)
- [ ] Deploy with GitHub Pages and add the live link above

## Contributing

Suggestions and fixes are welcome.

1. Fork the repository
2. Create a branch: `git switch -c feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request describing what you changed

## Author

**Shreyash**
Learning cloud engineering, with a focus on Linux, Bash, Python, Git, and AWS.

- GitHub: [add your profile link]
- LinkedIn: [add your profile link]

---

If you found this project useful, consider giving it a star.
