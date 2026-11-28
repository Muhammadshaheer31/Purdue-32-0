# Purdue-32-0

## Project Goal
A Java terminal game where you build a Purdue basketball lineup from different seasons and try to go 32-0. Spin a random season, draft a player for an open position, and simulate a season using your team's rating.

## MVP
- Load 48 player-season entries from a CSV covering 2019-20 through 2023-24.
- Spin a random unused season and display numbered player options.
- Draft one PG, SG, SF, PF, and C. Filled positions are removed from later choices.
- Calculate the average rating of the five selected players.
- Simulate 32 games and display each result and the final record.
- Reject non-numeric and out-of-range player choices.

## How to Run
Install a Java Development Kit (JDK), which includes both `javac` and `java`. The code has been compiled and tested with Java 21. No external libraries are required.

Download and extract the repository, or clone it:

```bash
git clone https://github.com/Muhammadshaheer31/Purdue-32-0.git
cd Purdue-32-0
```

Open a terminal in the main `Purdue-32-0` folder containing both `src` and `data`, then run:

```bash
javac src/Player.java src/Main.java
java -cp src Main
```

If `javac` is not recognized, check that a JDK is installed and its `bin` folder is on your PATH. If the CSV cannot be found, check that the working directory is the main project folder.

## How to Play
1. Read the spun season and the available numbered players.
2. Enter a player's number and press Enter.
3. Repeat until all five positions are filled. Each season is used once per draft.
4. Read your completed lineup, average rating, game results, and final record.

5. At `Play again? (y/n):`, enter `y` for a fresh draft or `n` to quit. Uppercase letters work too.

Each replay resets the lineup, available seasons, open positions, and record. Results vary because spins and games are random.

## Ratings and Simulation
Player ratings use season statistics and a custom game formula. The full formula, sources, and limitations are in [Player Rating Formula](docs/PLAYER_RATING_FORMULA.md). The position labels are simplified game assignments.

Team rating is the sum of the five player ratings divided by five, displayed to one decimal place. The simulation uses the unrounded average.

Each game generates a fictional opponent rating from 45 to 80 inclusive. These are game settings, not ratings of real college teams.

```text
winChance = 0.50 + (teamRating - opponentRating) * 0.02
```

Limit the chance to 0.05 through 0.95. Equal ratings give a 50% win chance; each point of rating difference changes it by two percentage points before applying those limits. A random number from 0 inclusive to 1 exclusive determines the result. Better ratings improve the odds but do not guarantee wins. This simple model has not been calibrated to real game outcomes.

## Tools and Data
- Language: Java.
- Standard library: Scanner, File, ArrayList, and Random.
- Storage: local CSV files; no database or API calls during gameplay.
- Data source: official [Purdue Athletics archives](https://purduesports.com/mbb-archives), with individual PDF links in the rating documentation and statistics audit.

## Files
| File | Purpose |
| --- | --- |
| `src/Main.java` | CSV loading, drafting, team rating, and season simulation |
| `src/Player.java` | Player fields, constructor, getters, and display text |
| `data/players.csv` | Game's four-column player dataset |
| `data/player_stats_audit.csv` | Original stats, rating calculations, and source links |
| `docs/PLAYER_RATING_FORMULA.md` | Player rating method and data limitations |
| `einsenhower_diagram.pdf` | Feature prioritization matrix |
| `system_diagram.png` / `system_diagram.pdf` | Exported system diagram |
| `system_diagram.drawio.xml` | Editable diagram source |
| `tests/` | Reserved for future test files |

## Checks Completed
The current implementation compiled successfully with Java 21. Checks during development covered roster filtering, valid and invalid player input, completing five distinct positions from five distinct seasons, calculating the average rating, and producing exactly 32 game results with matching win/loss totals. Replay checks also covered two consecutive games, fresh seasons and positions, uppercase answers, invalid and blank answers, quitting, and end of input. These checks were run separately; `tests/` does not currently contain an automated test suite.

## Roadmap
- [x] Complete the MVP: draft five positions, calculate a team rating, and simulate 32 games.
- [x] Schedule feature: play again without restarting the program.
- [ ] Save and display the best record.
- [ ] Add more seasons and players.
- [ ] Head-to-head drafting and matchups.
- [ ] Real Big Ten opponents with their own ratings.
- [ ] March Madness bracket mode.
- [ ] Web version with a leaderboard.

The current version is a single-player terminal game. It does not save records or support head-to-head play yet.
