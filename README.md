# Clash Royale Database

CSC 4480 final project using SQLite.

## Team
- Xavier Kolmer
- Jack Orendac
- Noah Pletcher
- Tyler Ruoff

## Project
This database stores players, cards, decks, and battle results.

## Tables
- Player
- Deck
- Card
- DeckCard
- Battle

## Files
- schema.sql: creates the database tables
- seed.sql: inserts sample data
- queries.sql: demonstrates database operations
- tests.sql: checks database rules
- docs/: final ER diagram
- screenshots/: query and test results

## Setup
1. Install the SQLite command-line tool if needed. Run `sqlite3 --version` to check that it is available.
2. Open a terminal in the project folder and start SQLite with a fresh database file. If `clash_royale.db` already exists, use a new filename.

   ```sh
   sqlite3 clash_royale.db
   ```

3. At the `sqlite>` prompt, enable foreign keys, create the tables, and load the sample data.

   ```text
   PRAGMA foreign_keys = ON;
   .read schema.sql
   .read seed.sql
   ```

4. Run the example queries and tests.

   ```text
   .headers on
   .mode column
   .read queries.sql
   .read tests.sql
   ```

5. Type `.quit` to exit SQLite.
