# Number Guessing Game - JavaFX + MySQL

This project is the JavaFX variant of the Number Guessing Game.

## Features
- JavaFX GUI (no Swing)
- Random number between 1 and configurable max number
- Limited attempts per round
- Save scores to MySQL (player name, attempts, max number, timestamp)
- View top scores from DB

## Setup
1. Install Java 17+.
2. Edit `src/main/resources/config.properties` with your MySQL credentials.
3. Run the SQL script `src/main/resources/schema.sql` to create the database/table:
   ```sql
   SOURCE src/main/resources/schema.sql;
   ```
4. Build and run with Maven (javafx plugin):
   ```bash
   mvn clean package
   mvn javafx:run
   ```
   Or run the assembled jar:
   ```bash
   java -jar target/NumberGameJavaFX-1.0-SNAPSHOT-jar-with-dependencies.jar
   ```

## Notes
- Do not commit real DB passwords to public repos.
- If javafx:run fails on your platform, install the matching JavaFX SDK or use the correct javafx.version and platform classifiers.
