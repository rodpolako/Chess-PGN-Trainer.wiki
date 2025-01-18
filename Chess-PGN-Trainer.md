# Overview
Online tool that opens chess PGN files and allows the user to practice the moves.  This tool is to help with drilling, ***as efficiently as possible***, a set group of puzzles/games in an appropriately configured PGN file. Once the set is complete, the player sees how many errors they made as well as how long the set took to complete.

The original design goal was to help with implementing a learning approach where a player repeatedly completes the same series of puzzles, striving to reduce both errors and time needed with each round.
The idea for this came from a recommendation by Dan Heisman (https://www.danheisman.com/recommended-books.html) on how to practice tactics puzzles.  In the article, Dan strongly recommends the idea of "repeatedly going through the book faster and faster until you can get 85%+ within 10-15 seconds". You can read about my own results following this approach using this tool [here](https://www.chess.com/forum/view/for-beginners/applying-dan-heismans-guide-to-using-chess-tactics-for-students).

Since then, the tool has grown and can now be used to:
* Practice puzzles
* Practice openings for black or white
* Practice entire games (useful for learning full games or for playing solitaire chess such as "Guess the Move")

See the sample PGN files in the /examples folder for more information.  The samples include puzzles, openings for both white and black, as well as some famous games to practice.  Also included is a PGN of a slighly modified [Aman Hambleton's reset mate](https://www.youtube.com/watch?v=XAlcDWQ6iTM) for those who want to practice that sequence along with the same sequence mirrored for black pieces.

[A live online copy of tool is available here](https://rodpolako.github.io/)

![Screenshot](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main/screenshot.png)

PGN Files need only three parts:
* FEN - The representation of the board and associated information. Only needed to set up the board in a specific position.  If practicing games/openings this is not required.
* The moves for both white and black.
* (Optional) the "Event" tag so that the puzzle has a label that shows below the progress bar.

Here is an example PGN created using the analysis board from [chess.com](https://www.chess.com) with a really basic endgame that was just saved to a file.
```
[Event "Example 1"]
[Site "?"]
[Date "????.??.??"]
[Round "?"]
[White "?"]
[Black "?"]
[Result "1-0"]
[SetUp "1"]
[FEN "7k/8/8/3Q1K2/8/8/8/8 w - - 0 1"]

1. Kf6 Kh7 2. Qf7+ Kh8 3. Qg7# 1-0
```
The same puzzle created in [Lichess](https://lichess.org) via the analysis board generates the following file and also works with this tool. 

**Note:** there is no "Event" tag generated so you would need to add this tag if you want to label the puzzle.  Otherwise it works the same.
```
[Variant "From Position"]
[FEN "7k/8/8/3Q1K2/8/8/8/8 w - - 0 1"]

1. Kf6 Kh7 2. Qf7+ Kh8 3. Qg7#
```

Use the "Open PGN file" button to open this file and you can practice this puzzle.  

The PGN file can have any number of puzzles or games so you can work through a set in one shot.
