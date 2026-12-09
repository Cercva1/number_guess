# Number Guessing Game

A Bash game that picks a random number between 1 and 1000 and gives hints until you guess it. Players and their games are stored in PostgreSQL, so returning players see their history and best score.

Part of the **freeCodeCamp Relational Database certification**, which I completed in June 2026. The other projects: [universe](https://github.com/Cercva1/universe) · [worldcup](https://github.com/Cercva1/worldcup) · [salon](https://github.com/Cercva1/salon) · [periodic_table](https://github.com/Cercva1/periodic_table) · [number_guess](https://github.com/Cercva1/number_guess)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

## Files

- `number_guess.sh` · the game
- `number_guess.sql` · database dump (`users` table with games played and best score)

## Run it

```bash
psql -U postgres < number_guess.sql
./number_guess.sh
```

## What I practised

- Keeping state between runs in a database
- Input validation (integers only) and loops in Bash
- Updating per-player stats after each game

---

Made by **George Tsertsvadze** · [Portfolio](https://cercva1.github.io) · [LinkedIn](https://www.linkedin.com/in/george-tsertsvadze-9334b8350/)
