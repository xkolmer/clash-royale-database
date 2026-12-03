# CSC 4480 Final Project Contributions

**Project:** Clash Royale Database

## Xavier Kolmer

I designed and implemented the five-table SQLite schema in `schema.sql`, including the primary and foreign keys, the composite key that prevents duplicate cards in a deck, and the constraints for battle participants and winners. I also prepared the starter dataset in `seed.sql` and verified in VS Code that it loaded an eight-card deck and a battle into the database.

## Jack Orendac

I expanded Xavier’s starter dataset in `seed.sql` to include 10 players, 20 cards, 20 decks, and 30 battles. I kept the card selection small so that multiple decks would share some of the same cards. The sample cards use their names, rarities, and elixir costs from Clash Royale. I started the IDs for the new records at 10 to avoid conflicts with the IDs used in Tyler’s tests. I also included draws with a `NULL` winner, players with no wins, and a card that wasn’t used in any deck.

## Noah Pletcher

I wrote `queries.sql` to look up players, list the cards in a deck, show battle history, count wins, and identify the most-used cards. I also wrote a demo that inserts a player, retrieves the new record, and rolls back the insert so the demo can be run again. I saved the query results in `Query_Results.txt` and added the SQL walkthrough to our presentation.

## Tyler Ruoff

I wrote 13 tests in `tests.sql` to check that the database accepts valid data and enforces its constraints. I tested valid cases such as adding a player with a set trophy count, adding a player with the default trophy count, and recording a battle that ended in a draw. I also checked that the database rejected invalid data such as a duplicate username, a negative trophy count, and a card that costs 0 elixir. During testing, I found that the schema allowed cards to cost more than 10 elixir. I updated the constraint in `schema.sql` to enforce the valid range of 1 to 10 elixir and retested it.
