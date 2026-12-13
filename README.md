# Alex Performance Lab

Static training dashboard for running and trail.

## Public activity dataset

At the athlete's explicit request, this public repository contains 24 original Garmin activity ZIP archives in \`data/raw/\`, a derived activity and lap index in \`data/athlete.json\`, personal race results, goals, training summaries, and sport-related profile notes. The archives include original FIT files and their GPS/time-series data.

Heart rate is excluded from the public summaries and dashboard calculations for the Madrid 2026 half marathon, Porto 2026 half marathon, and Trail de la Calme 2026 because those recordings were made without the chest strap and were declared unreliable. Raw original archives are retained as requested.

## App features

- Dashboard totals, weekly volume and the activity timeline.
- Monthly calendar, manual session planning, and post-session notes.
- FIT/ZIP import in the browser for future activities.
- Personal bests, race history, target races, and recovery check-ins.
- Local IndexedDB storage for new uploads and settings.

## Deployment

The \`main\` branch is deployed to GitHub Pages through \`.github/workflows/pages.yml\`. Repository Pages source must be set to **GitHub Actions** in Settings → Pages.

## Data handling

The historical dataset and original activity archives are public in this repository. New files imported through the site stay in the local browser database and are not uploaded to GitHub. There is no Garmin Connect or Strava account connection.