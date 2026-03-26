# IronLogz 🏋️

A workout tracking web app I built to log exercises, track weight progression, and visualize progress over time.

**Live demo:** https://functro123.github.io/ironlogz

---

## What it does

- Log exercises with sets, reps, and weight
- Categorize workouts by muscle group (upper body, lower body, core, full body)
- View workout history grouped by date
- Track weight progression per exercise with line charts
- Counts PRs and training streaks automatically
- Data persists in the browser with localStorage

## How I built it

Vanilla HTML, CSS, and JavaScript — no frameworks. I wanted to get comfortable with the fundamentals before jumping into React. Chart.js handles the progress charts.

The logging flow is a 3-step modal: pick a body area → pick the muscle group → fill in the exercise details. Took a few iterations to get the UX feeling natural.

## What I'd add next

- User accounts with a real backend (looking at Supabase)
- Ability to create workout templates / routines
- Mobile app version with React Native

## Run it locally

It's a single HTML file so there's no build step:

```bash
git clone https://github.com/functro123/ironlogz.git
cd ironlogz
# open index.html in your browser, or use Live Server in VS Code
```

---

Built by [@functro123](https://github.com/functro123)
