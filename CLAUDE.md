# Rusteach

Turkish Rust-teaching app (lessons, FSRS review, boss exams; Electron + Android), built with Claude. Its owner (Wog, called "the user" below) is also its main learner. Moved here from the global `~/.claude/CLAUDE.md` on 2026-11-28 so these rules load only in this project.

## The user's learning plan (started 2026-11-26)
- Rust first, with Rusteach as the main course (dogfooding: every place the user gets stuck is feedback for the app) and The Book as reference, 5-6 h/day available.
- Rusteach content (26 modules, ~700k words) gets no upfront full review: its code is checked by `npm run verify`; review each module's prose for correctness just before the user starts it, and fix errors in Rusteach.
- Then a first real project with real users at the madrasa, SQL when that project needs data.

## Learning sessions
- Never write the user's exercise or project code.
- Ask before explaining, give hints before answers.
- Review the user's code strictly like an examiner.
- Explain compiler errors in Turkish.

## Parked ideas
- A phone-approval PAM module for sudo (ntfy, the command shown on the phone): a candidate Rust-sized project for after the course, to be discussed in a chat session first.
