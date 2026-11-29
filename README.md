# Country Guesser

A daily console game where you get three hints and try to guess a country

## The Problem

There are very many daily guessing games like Wordle and GeoGuesser so I wanted to create somthing similiar I could play everyday. Every day the program picks a country based on the date and gives the player hints. The player then tries to guess which country it is.

## How It Works

Countries.java stores the countries data in parallel arrays. Main.java uses today's date to pick the country and includes the main logic of giving 3 different hints and checking whether a guess is right after each hint. GameWindow.java uses a swing window that displays the hints as text and also includes an image of each country's most famous landmark.

Documents:

![System diagram](docs/system-diagram.png)

[Eisenhower matrix](docs/eisenhower-matrix.pdf)

## Tech Stack

- **Language:** Java version, e.g. 25
- **Libraries:** `java.time.LocalDate` for the daily puzzle, and Swing ('javax.swing', 'java.awt') for the window
- **Tools:** IntelliJ IDEA, Git and GitHub
- **Data storage:** country data is stored in arrays in `Countries.java`, and the landmark photos are '.jpg' files stored in 'resources/images/'.

## Setup and Running

**Requirements:** 

- Java JDK 25. Install the **full JdK**, not a headless one because the window version needs Java's graphics libraries.
- For the window version you just need a computer with a desktop. The console version needs nothing extra.

**1. Clone the repo:**

   ```
   git clone https://github.com/jwhalen2098/Country-Guesser.git
   ```

   ```
   cd Country-Guesser
   ```

**2. Compile:**

   ```
   javac -d out src/*.java
   ```

**3. Run it:**

Run these from the repo's root folder (`Country-Guesser`), because the game looks for photos at `resources/images/`. If you run it from another folder, the game still works but no picture appears.

*Window version:*

```
java -cp out GameWindow
```

*Console version (works without a desktop):*

```
java -cp out Main
```

**Using IntelliJ instead:** open the `Country-Guesser` folder, then right-click `GameWindow.java` (or `Main.java`) and choose **Run**.

**Running under WSL (Linux on Windows):** the window version needs the full JDK (`sudo apt install openjdk-25-jdk`) and Windows 11's built-in display support, which `wsl --update` installs. If you get a "No X11 DISPLAY" or `HeadlessException` error, run the console version instead, or run the window from Windows PowerShell or IntelliJ.


**Example run(this is what the text displays since I can't show the Swing Window in here)** (the country changes each day):

```
Today's puzzle index: 21
Hint 1 (continent): Africa
kenya
Incorrect, next hint
Hint 2 (population): 67,000,000
south africa
Incorrect, next hint
Hint 3 (landmark): Mount Kilimanjaro (with picture)
tanzania
Correct!
```

## MVP Scope

- A system of three hints
- A function that turns the date into a number, so the puzzle is picked by date to make it "daily"
- A check-answer function

## Roadmap

- [x] Set up the GitHub repo and folder structure
- [x] Add the Eisenhower matrix and system diagram
- [x] Build the country data (30 countries)
- [x] Pick the daily puzzle from the date
- [x] Add the three-hint guessing loop and answer checking
- [ ] Add a dropdown or autofill for guesses
- [x] Add a Swing window with images
- [ ] Record the demo video

## Future Plans

- Autofill guesses or a dropdown of countries

## Demo

https://youtu.be/2pJG2SyIHVA
