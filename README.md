# Sudoku

An ad-free Sudoku game with six levels, graded by solving technique. It runs in any browser, and stats are kept in the player's own browser.

## Web leaderboard (Firebase)

Players pick a name before their first game. The shared leaderboard has Total points (the score of every puzzle a player solves, added up), All levels (their best on each level, added up) and one board per level. The leaderboard uses Firebase's free Spark plan. Until `leaderboard-config.js` is filled in, the game works without it.

1. Go to the Firebase console and create a project. Google Analytics isn't needed.
2. In **Project settings > General > Your apps**, add a **Web** app. Copy `apiKey` and `projectId` from the settings it shows into `leaderboard-config.js`.
3. In **Build > Authentication**, click **Get started**, open **Sign-in method** and turn on **Anonymous**. Each browser gets a private id, so only it can change its own name and scores.
4. In **Build > Firestore Database**, click **Create database** and keep the database ID `(default)`. Start in production mode and pick a location near your players.
5. In the database's **Rules** tab, replace the rules with the contents of `firestore.rules` and click **Publish**.

The `apiKey` is not a secret. It only identifies the project, and the rules decide what anyone can read or change.

To remove a rude name, delete the player's document in `players` and the name's document in `names` from the Firestore console.
