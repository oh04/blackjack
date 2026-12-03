# Blackjack

A Java Blackjack game with Swing and command-line interfaces that share the same game rules. The game persists the player balance and win, loss, and push totals between sessions.

![Blackjack Swing interface](docs.screenshots/gameplay.png)

## Run

Requires Java 21 or later and Maven.

```bash
mvn clean package
java -jar target/blackjack-1.0-SNAPSHOT.jar
```

To play in the terminal:

```bash
java -cp target/classes blackjack.BlackjackApp
```

## Game rules

Start with $100 in simulated money. Enter bets in cents, using a positive even amount within your balance. Blackjack pays 3:2, wins pay 1:1, and pushes return the bet. Aces count as 1 or 11. The dealer stands on 17, including soft 17. Double down on your first two cards to draw one final card if your balance allows it. Splitting, insurance, and surrender are outside the current rules.

Finish the round before closing the window. The game saves your balance and stats to `player.properties` in the working directory. Use New Profile to reset them, or in the CLI use `h`, `s`, `d`, and `q` at the bet prompt to save and quit.

## Design and tests

`BlackjackGame` handles rounds and payouts. `Card`, `Deck`, and `Hand` handle scoring, while `Player`, `PlayerStats`, and `PlayerSave` track and persist results. The Swing UI uses a timer for dealer draws without blocking the interface. The JUnit tests use prepared decks to cover ace scoring, payouts, betting, double down, and dealer turns without random draws.

```bash
mvn test
```

Earlier versions and manual checks are in [learning](learning/README.md).
