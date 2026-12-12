# FacultyQuest

**Your Classroom in Game Mode**

FacultyQuest is a set of short, realistic games for undergraduate and postgraduate faculty. You make the decisions a lecturer makes every week, see what happens, and learn from expert feedback. It runs in any modern browser, on laptops, tablets and phones, online or offline.

![FacultyQuest home page](assets/social-preview.png)

**Play it here:** https://YOUR-GITHUB-USERNAME.github.io/facultyquest/

---

## What's inside

### 7 games

| Area | Game | What you do | Time |
|---|---|---|---|
| Teaching and Learning | Teach a class | Teach a one-hour class to 12 students with different personalities. Pick an activity every 10 minutes, handle surprises, and get a lesson observation report. | 6 to 8 min |
| Assessment and Feedback | Mark essays | Mark six student answers, choose the most useful feedback, then compare with an expert marker. | 5 min |
| Academic Integrity and AI | Quick decisions | Ten short cases about AI and cheating. Decide quickly: allowed, allowed if declared, a breach, or more evidence needed. | 3 min |
| Student Wellbeing | Talk to a student | A worried student asks for help. Choose what to say and watch her trust change. | 4 min |
| Research Ethics | Find the mistakes | Read a student's research plan and find every ethics problem. | 4 min |
| Research Language | Fill the words | Complete research sentences with the right term, or put the words in the right order. | 4 min |
| Quality and Accreditation | Plan your week | The accreditation panel visits in five days. Choose the most important jobs. | 5 min |

Every game ends with a score, a review of your choices, key points to remember, and a score card you can share on LinkedIn.

### 10 group activities for workshops

Two truths and one lie (with an academic edition), Year of memory, Mood pictures, One word (live word cloud), Back-to-back drawing, Silent line-up, Academic charades, Swift swap, Workshop charter, and Common thread. Each has its own timer, scoreboard or prompts, ready to show on a projector.

### Also included

- A personal profile chart and a certificate after all seven games
- A leaderboard for the live classroom game on each device
- Light and dark mode, large-screen scaling for projectors, and touch support
- Works offline and can be installed as an app

---

## Screenshots

| | |
|---|---|
| ![Choose a game](docs/screenshots/games.jpg) | ![Live classroom](docs/screenshots/classroom.jpg) |
| ![Talk to a student](docs/screenshots/conversation.jpg) | ![Result and score card](docs/screenshots/result.jpg) |
| ![Live word cloud](docs/screenshots/word-cloud.jpg) | ![On a phone](docs/screenshots/phone.jpg) |

---

## How to use it

1. Open the link and type your name. It appears on your score cards.
2. Pick a game. Each one starts with three short "How to play" steps.
3. Read the feedback after each choice, then share your score.

Your scores are saved in your browser on that device. Nothing is sent to any server.

### Install it as an app (works offline)

After the page has opened once with internet, it keeps working with no connection.

- **Chrome or Edge on a computer:** click **Install app** at the top of the page, or the install icon in the address bar.
- **Android:** open the browser menu (⋮) and tap **Install app** or **Add to Home screen**.
- **iPhone or iPad:** open the link in Safari, tap the **Share** button, then **Add to Home Screen**.

---

## Publish your own copy on GitHub Pages

1. Create a new public repository on GitHub named `facultyquest`.
2. Upload all the files in this folder, keeping the same folder structure.
3. In the repository, go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two, the site is live at `https://YOUR-GITHUB-USERNAME.github.io/facultyquest/`.
5. In `index.html` and this README, replace `YOUR-GITHUB-USERNAME` with your GitHub username, so link previews on LinkedIn show the right image.
6. Optional: in **Settings > General > Social preview**, upload `assets/social-preview.png`.

---

## Project structure

```
index.html              The whole app: games, styles, fonts and logic in one file
manifest.webmanifest    App name, colours and icons for installing
sw.js                   Offline support (caches the app after the first visit)
icons/                  App icons
assets/                 Social preview image
docs/screenshots/       Images used in this README
.nojekyll               Tells GitHub Pages to serve the files as they are
```

There is no build step and nothing to install. Fonts are embedded, so the app does not depend on any outside service. `index.html` also works on its own: open it directly in a browser for a quick offline copy.

## Browser support

Current versions of Chrome, Edge, Firefox and Safari on Windows, macOS, Android and iOS. Internet Explorer is not supported.

---

Idea by Ziauddin and developed by AI.
