# J9 Fit

A personal weekly training planner and log, designed for a phone at the gym. It combines steady treadmill cardio, dumbbell strength work and mobility under one idea: consistency over intensity.

**[Open the planner](https://jennineliu.github.io/J9-fitness-plan/)**

## The week

| Day | Session | What's in it |
| --- | --- | --- |
| Mon | Full body A | 30 min treadmill + 30 min dumbbells |
| Tue | Aerobic endurance | 40 min steady walk + 5 min mobility |
| Wed | Full body B | 30 min treadmill + 30 min dumbbells |
| Thu | Active recovery | 40 min steady walk + 10 min mobility |
| Fri | Full body C | 30 min treadmill + 30 min dumbbells |

Weekends are for rest or gentle walks.

## What it does

- **Workouts:** shows each day's treadmill settings and exercises. Tick things off and log weights, cardio minutes, heart rate, sleep and notes.
- **Progress:** charts the selected week's cardio minutes, lists sleep and notes, and exports your full log as a CSV.
- **My plan:** has a 15-exercise library with setup, form cues and demo links, plus the 12-week progression and training guidelines.

A strength day counts as done when cardio and all six exercises are ticked. A cardio day needs cardio and mobility.

## Run it

Open `index.html` in a browser. There is nothing to install, and only the demo links need an internet connection.

## Your data

Logs are saved in the browser you use, on that device. They don't sync, and clearing the browser's site data deletes them. Export a CSV now and then as a record; the app can't import it back.

## Change the plan

Everything is in `index.html`. The main lists are near the start of the script:

- `titles`: the name of each day's session
- `workouts`: exercises, reps and muscle groups for each day
- `exerciseReference`: the exercise library

Two things to watch:

- Exercise names must match exactly in `workouts` and `exerciseReference`, or the "How to do it" button won't find them.
- Ticks and weights are saved by an exercise's position in the list, so reordering a workout changes which exercise past entries appear under.

## Safety

This is an educational planner built around one person's needs, not medical advice. Check with a clinician before following it, and stop if you have chest discomfort, dizziness or unusual breathlessness.
