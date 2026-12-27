<div align="center">

# Custom Syllabus Tracker

### A simple, personal space to organise your syllabus and track your study progress.

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/No_Dependencies-2E8B57?style=for-the-badge" />
</p>

*Add your subjects, turn topics into checklists, and keep track of what’s left before exams.*

</div>

---

## Features

| Feature | Description |
|---|---|
| **Subject tracking** | Add subjects, credits and exam dates. Rename or remove subjects anytime. |
| **Syllabus checklist** | Paste topics to automatically create checkable lists, organised by modules. |
| **Progress overview** | Track completion for each subject and across your entire syllabus. |
| **Exam countdown** | See time remaining until each exam, with an estimated topics-per-day pace. |
| **Study tools** | 25-minute focus timer, study streak, 7-day activity and topic search. |
| **Backup & themes** | Export or import your data as JSON and switch between light and dark themes. |

## Getting Started

No installation or build step required.

1. Download or clone this repository.
2. Open `index.html` in your browser.
3. Add a subject, enter its exam date and paste your syllabus.
4. Create your checklist and start tracking your progress.

```bash
git clone https://github.com/shellyjellyyy/custom-syllabus-tracker.git
cd custom-syllabus-tracker
```

Then open `index.html`.

## Adding Syllabus Topics

Paste a comma- or semicolon-separated list. Use `#` or `Module` at the start of a line to create a module heading.

```text
# Module I - Introduction
Basics of Computing, Number Systems, Logic Gates

# Module II - Architecture
CPU, Memory Organisation, Instruction Set
```

The tracker detects the topics and groups them under the headings automatically.

## Tech Stack

- **HTML5** — page structure
- **CSS3** — styling and responsive layout
- **Vanilla JavaScript** — checklist, progress calculations and study tools
- **localStorage** — saves data in your browser

## Deployment

The project can be hosted for free with **GitHub Pages**:

1. Push the project to a GitHub repository.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Data & Privacy

Your subjects and progress are stored locally in your browser using `localStorage`. There is no account, backend or cloud sync. Use **Export backup** to save your data and **Import backup** to restore it in another browser or device.

---

<div align="center">

**Made for focused study, one topic at a time.**

</div>
