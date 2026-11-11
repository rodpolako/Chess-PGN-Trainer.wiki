# Chess PGN Trainer
Online tool that opens chess PGN files and allows the user to practice the moves.  This tool is to help with drilling, ***as efficiently as possible***, a set group of puzzles/games in an appropriately configured PGN file. Once the set is complete, the player sees how many errors they made as well as how long the set took to complete.

The original design goal was to help with implementing a learning approach where a player repeatedly completes the same series of puzzles, striving to reduce both errors and time needed with each round.
The idea for this came from a recommendation by Dan Heisman (https://www.danheisman.com/recommended-books.html) on how to practice tactics puzzles.  In the article, Dan strongly recommends the idea of "repeatedly going through the book faster and faster until you can get 85%+ within 10-15 seconds". 

Since then, the tool has grown and can now be used to:
* Practice puzzles
* Practice openings for black or white
* Practice entire games (useful for learning full games or for playing solitaire chess such as "Guess the Move")

See the sample PGN files in the /examples folder for more information.  The samples include puzzles, openings for both white and black, as well as some famous games to practice.  

Also included is a PGN of a slightly modified [Aman Hambleton's reset mate](https://www.youtube.com/watch?v=XAlcDWQ6iTM) for those who want to practice that sequence along with the same sequence mirrored for black pieces.  The PGN also highlights some of the annotation features available including embedding a YouTube video as well as comments during the move sequence.

[A live online copy of tool is available here](https://rodpolako.github.io/)

![screenshot](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//public/screenshots/screenshot.png)
## Features
This tool has a number of features that you might find useful:
* Auto move to next puzzle - Automatically advances to the next puzzle/game upon completion of the current one.  This can be disabled via the use of the "Next button" option.
* Play both sides - Allows the player to play both sides of the puzzle/game
* Randomize - Presents the puzzles/games in the set in a random order
* Flipped - Allows you to play the puzzle/game from the other side of the board.  May help to develop sense when a given tactic is being used on you.
* Play Opposite Side - Allows the player to go second instead and makes the computer play the first move from the PGN.  There are two use cases for this feature: 
  <div style="padding-left: 2em;"><ol><li>When the puzzles you have all include the move prior to the puzzle position.  This will make the app play the first move and then you finish it from there.</li>
  <li>When you want to practice opening defenses instead of puzzles.  For example, if you wanted to practice a defense as black, load a PGN with the move order you want to practice and this feature will play as white and play the moves in the PGN while you play the response.  Recommended that you use the Flipped option in conjunction with this one.</li></ol></div>

* Analysis board - More useful for puzzles, this option generates a link to a Lichess analysis board of the currently displayed position. Useful when you want to analyze a specific puzzle during a run in order to analyze or troubleshoot.  This link will always be available via the magnifying glass next to the progress bar which if clicked will open an analysis board in Lichess in a new tab.
* Pause - Useful if you are doing a large number of puzzles/games and need to step away.  Click on the pause button and the board will clear and the timer will stop.  Click Resume in order to continue.  Your elapsed time will not include the paused time.
* Hints - You can press the hint button at any time during a puzzle/game to see the next expected move.  Just know that if a hint is used, it will be counted as an error in your performance.
* Restart/replay - You can repeat the current puzzle/game set upon completion with a single click. Useful if you want to try again with the same settings.  When the current set is complete, just click on "Restart" to try the current PGN file again.  If you want, you can choose different settings like random, flipped, etc. before restarting.
* Feature settings via PGN Tags - You can configure a PGN to set a default combination of features by adding the relevant tag to the top of the PGN.  See the [wiki](https://github.com/rodpolako/Chess-PGN-Trainer/wiki#default-settings-via-pgn-tags) for details.
* Responsive design allows the app to be used in either portrait or landscape mode which means that it is able to be used on phones and tablets along with desktop.
* Choice of multiple piece designs - Note this will reset the board so don't change sets while in the middle of puzzle set.
* Ability to specify custom board colors either by manual entry or color picking 
* Dark mode  
* Ability to copy results to clipboard ready to paste into a spreadsheet such as Google Sheets or Microsoft Excel. 
* Ability to export results to CSV file
* Ability to add additional piece sets (either PNG for SVG) for hosted instances only.  Not available on github.io page.
* Support for annotations - Comments in PGN files will display in the annotation panel to the left of the board (or underneath in portrait mode).  Annotations can use HTML tags so the PGN comments can be fully featured with things like headings, bullets, bold, italics, links, thumbnails, video, etc. If present, annotations will display while completing the puzzle.  Board-level annotations, like circles and arrows is included and can be disabled via settings.  
**Note:** Annotations are best seen in a desktop environment with a standard display. The visible space for comments may be constrained when using the app in portrait mode (such as when on a phone).
* Ability to set the piece movement speed
* Support for variations.  PGN files can have any number of variations within and the tool will treat each one as a separate puzzle.  This is useful for puzzles with multiple responses by the opponent as well as for practicing openings.  See the example PGN files for more information.
* Sound effects (move, capture, check, checkmate, and error).  By default these are turned off to prevent distraction but can be enabled in the Settings menu
* **Experimental** text to speech to have the computer say the moves.  It currently has an issue due to the speed of the computer moves where your move won't get said since the computer plays the next move immediately and that will cancel the current speech and start the next one.  Works fine when playing both sides.  By default it is also disabled.  Works best in Chrome.
* Integration with Lichess studies.  You can access your studies on Lichess and drill a chapter or an entire study directly without the need to download a pgn. See the [Wiki](https://github.com/rodpolako/Chess-PGN-Trainer/wiki#lichess-study-integration) on how exactly to use this feature.
* Ability to set a maximium move depth (ply)

## Setup Instructions
If you just want to use the trainer and and not bother hosting the page yourself, you can just use the live link [here](https://rodpolako.github.io/).  The latest version of the trainer will always be hosted there.

If you want to host a copy on your own environment and/or make changes:
1. Download & extract the zip into a folder and start a web server from there.
2. In a browser, point to ```index.html```.  On my own setup, the URL is ```localhost:8000/index.html``` but may be different for your setup.  Refer to your web server for details.

### Docker

To build the Docker image locally using the example Dockerfile, pull the git repository and use the following command:

```sh
docker build --no-cache -t chess-pgn-trainer -f ./docker/Dockerfile ./docker
```

This will build the Docker image with the latest version of the repository.

Once the image is built, you can run the container using the example docker-compose.yml file in the repository:

```sh
docker compose -f ./docker/docker-compose.yml up -d
```

Then navigate to http://your-server-ip:3000 in your browser to access the page.

## Usage
1. Click on "Open PGN File"
2. Navigate to the desired PGN file and then click on OK
3. Activate any desired features (such as random, flipped, play both sides)
4. When ready, click on start and the first puzzle in the set will be displayed and you can make your first move.
5. When the puzzle/game is finished, the next puzzle/game in the set will be automatically loaded. This is the default action unless you select the "next button" option.  If you used the "next button" option, click on the next button to proceed to the next puzzle.
6. When the set of puzzles/games is complete, your final stats will be displayed.
7. You can pause any time if you need to step away.
8. If you get stuck you can get a hint by clicking the hint button.

You can then start a new PGN file by repeating these steps.

Once a test group is completed, tool displays the following performance information:
* Number of errors
* Time to completion
* Average time per puzzle/game (Calculated)
* Error rate (Calculated)

![screenshot](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//public/screenshots/screenshot2.png)

If you made any errors, you will two additional options.  The first allows you to retest immediately on just the variations you failed.  The second allows you to download a PGN of the errors for later study.

![screenshot](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//public/screenshots/screenshot4.png)

# The PGN File format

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
The same puzzle created in [Lichess](https://lichess.org) via the *analysis board* generates the following file and also works with this tool. 

```
[Variant "From Position"]
[FEN "7k/8/8/3Q1K2/8/8/8/8 w - - 0 1"]

1. Kf6 Kh7 2. Qf7+ Kh8 3. Qg7#
```
> [!NOTE]
> There is no "Event" tag generated so you would need to add this tag if you want to label the puzzle.  Otherwise it works the same.
>
> If you want Lichess to create event tags, create a study and put the puzzle in there.  Upon exporting the PGN, Lichess will add an Event tag with the study & chapter name.  As an example, "Chapter 1" in a study called "Study 1" will produce a PGN with the event tag "Study 1: Chapter 1"

Use the "Open PGN file" button to open this file and you can practice this puzzle.  

The PGN file can have any number of puzzles or games so you can work through a set in one shot.

## Default settings via PGN Tags
You can set the default options via custom tags in the PGN.  For example, if you have a set of puzzles/games that you always want to be in random order, you can add a tag to the top of the PGN and it will automatically check the Randomize box when the file is loaded.
Here is the example PGN with the randomize setting turned on.
```
[PGNTrainerRandomize "1"]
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
Or another use case could be that you want to practice defenses as black and you have a PGN that has the move sequences you want to practice.  Ideally you would want to use the "flipped" and "play opposite side" options every time so that you see the board from black's perspective and the computer makes the opening move.  You can set that with the ```[PGNTrainerFlipped "1"]``` and ```[PGNTrainerOppositeSide "1"]``` tags in the PGN and every time you load that PGN going forward, those options will automatically be selected.  You can always de-select a setting if you want something different for a particular run.

The available tags are:
* ```[PGNTrainerBothSides "1"]``` - This will check the "Play both sides" option
* ```[PGNTrainerOppositeSide "1"]``` - This will check the "Play opposite side" option
* ```[PGNTrainerRandomize "1"]``` - This will check the "Randomize" option
* ```[PGNTrainerFlipped "1"]``` - This will check the "Flipped" option
* ```[PGNTrainerNextButton "1"]``` - This will check the "Next button" option
* ```[PGNTrainerMaxDepth "1"]``` - This will set the maximum depth of the variations (default is unlimited - valid values between 3 - 49)
* ```[PGNTrainerAutoStart "1"]``` - This will force the run to begin immediately without needing to click on Start

With the exception of the max depth tag, the value of the tag has to be 1 in order to activate.  Any other value or omission of the tag entirely will be ignored.

You can use any combination of the above tags.  Just insert the desired tag(s) at the top of the PGN.  

> [!NOTE]
> The only exception is selecting both "Play both sides" and "Play opposite side" at the same time (which is nonsensical). Any PGN file setting both of these options via the custom tags will have them both ignored. In this situation, update your PGN to remove one of these tags in order to set "Play both sides" **OR** "Play opposite side".

## The MoveColor Tag
* Support for a custom ```MoveColor``` PGN tag has been added which gives the ability to specify color to move when FEN indicates otherwise. This is used when puzzles are mixed where they <ins>**sometimes**</ins> make the first move to show you the move that led to the puzzle position.  If ALL puzzles in a set provide the first move and expect you to solve from the second (like Lichess), then the already existing "play opposite side" & "flipped" feature combo handles this and you don't need to have a separate tag.

The presence of this tag in a game will override the FEN.  Note:  Unlike the other tags which just go to the top of the file, this tag is at a per game level so it needs to be with the other tags for each game you need this functionality for.

Here is how it goes:

| FEN Position starts with:   | MoveColor states:   | Player makes:   |
|:-------------|:-------------|:-------------|
|white | white | 1st move as white |
|white | black | 2nd move and plays as black and board will flip |
|black | white | 2nd move and plays as white and board will flip |
|black | black | 1st move as black |

To use this tag and force which side the user plays just add a ```[MoveColor "w"]``` (for white) and ```[MoveColor "b"]``` (for black) to any game in a PGN.

## Non-standard PGNs
Some PGNs contain data that the parser does not handle well.  If you are having difficulty opening a file, remove non-essential components and try again.  

## Error loading PGN file
If you have an issue opening a specific PGN file the app will display a pop up and indicate the issue that the parser has found.  The error message will provide detailed information on where in the PGN the error was encountered. The error message will show the line and column number where the error occurred.  It will also show the exact character preceded with a double-asterisk along with some of the surrounding content of the PGN.  

As an example, if you had a PGN with a typo for a move (in this case Kq1), attempting to load the file will return the following:
```
SyntaxError: Expected "@", "x", or [a-h] but "q" found.

Error at line 38, column 14:
36: [PlyCount "3"]
37: 
38: 1... Bd5 2. K**q1 (2. h3 Bxe4+) 2... Bxe4 *
```
To fix your PGN, all you need to do is open the file in a file editor and go to the indicated line and character.  In this example I would go to the 38th line of this file and fix the issue at the 14th character.

# Performance Reporting #
> [!IMPORTANT]
> Version 1.13.6 introduces some changes to the data format.  If you are using records made in prior versions, be aware that the ***Round*** column no longer exists and the date column is now a date/time stamp.  A new column called ***Retry*** has been created and occupies the same location in the CSV that previously held the ***Round*** values.  Also, the ***filename*** and ***series*** columns have been updated to include Lichess Study and Chapter names if the test came from a Lichess study.
> If you were storing data in the old format, the recommendation is to use a new file for any runs done in the new format.  

## Download to CSV ##
The app will keep a record of every run you complete in the current session (ie: until you close your browser) and upon completion of a set you will have the option to download a CSV file of your all the session's performances in one batch via the "Download to CSV" button on the results screen.  This file can then be opened up in spreadsheet programs like Excel or Google Sheets and can function as a way to keep track of your progress.  By default, the CSV file will include all the header information so you know what each column contains.  You can disable the headers for subsequent entries via the settings menu.

The CSV file contains the following columns:
| Column Name   | Description   |
|:-------------|:-------------|
| date | The date & time the run was completed | 
| filename | The filename of the PGN (if it was a Lichess study the Study Name will be used instead) | 
| retry | An indicator if this particular run was a re-attempt | 
| series | The value of the first event tag in the PGN or the Chapter Name of a Lichess Study | 
| mode | Indicates if the puzzles this set were completed in random or sequential order | 
| setlength | The total number of puzzles in this set | 
| errors | The number of errors on this set | 
| totaltime | The total time spent on this set | 
| avgtime | The average time spent per puzzle | 
| errorrate | The average error rate | 

## Copy results to clipboard ##
By default, when you complete a set your performance is automatically copied to the clipboard which is useful for pasting into a new row of a spreadsheet containing your prior results.  It is recommended you download the CSV on your first run through and then open in Excel or Google Sheets.  With the spreadsheet open, you can then simply paste your results to a new line.  If needed, you can always re-copy your performance back to the clipboard by clicking on the "Copy results to clipboard" button on the results screen.

You can disable the automatic copying of the data to the clipboard via the settings menu.  If you have not activated permission for the browser to access the clipboard this feature will be disabled.

# Lichess study integration #
## Usage ##
You can drill directly from your Lichess studies via the "Library" button. All you need to do is enter in your user ID and (optionally) personal access token (PAT) in the relevant section of the settings menu. Once that is complete, the "Lichess Studies" library entry button will populate with all the studies associated with your user ID. (Note: this can take a while if you have a very large number of studies). You can use the "Load Studies" button at any time to refresh the list of available studies.

![Screenshot - Lichess Study Listing](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//src/components/lichess/screenshots/study-listing.png)

Clicking on a study will open a listing of all the chapters for that study. At the top of each chapter listing is the option "This entire study" which you can use to drill the entire study.  Otherwise, click on the desired chapter you want to drill and it will load.

Click on the study name again to collapse the list of chapters. The list of chapters will refresh every time you click to open a chapter listing.

Clicking on any chapter (or "This entire study") will load the latest version. Changes made to the study in Lichess will be visible the next time you load the study or chapter.  Once loaded, set any desired options and then click on "Start".

## How to get a Lichess API token ##
> [!NOTE]
> Note: An API token is only required for loading unlisted and private studies.  If you are only using public studies, then you don't need a token, just your Lichess user ID.

A Lichess API token is not the same as your Lichess password.  It is a special password that is designed to allow for direct communication to Lichess. If you haven't created a token yet, please visit [https://lichess.org/account/oauth/token/create](https://lichess.org/account/oauth/token/create) to generate a token:

Make sure you have "Read private studies and broadcasts" enabled when you generate the token. The "token description" can be anything you'd like as it is for your convenience. 

![Screenshot 4 - Lichess Token API Generation](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//src/components/lichess/pat.png)

Once you have the token, copy & paste it into settings and then try again.

Alternatively, you can use [this link](https://lichess.org/account/oauth/token/create?scopes[]=study:read&description=Chess+PGN+Trainer+Token) to take you to the API token page with the correct options pre-selected.



## Embedded PGN commands to set default settings ##
Much like the above section where default settings for app (such as always randomize) can be set via the use of PGN Tags, the same holds for Lichess studies.  There is a difference however.  Lichess does not allow the use of custom tags in their studies but they ***do*** allow the use of embedded commands via comments.  

In order to set an option for the app you need to go to the first chapter in the study and enter in one or more of the following commands as a **comment** before the first move.
```
[%PGNTrainerRandomize 1]
[%PGNTrainerBothSides 1]
[%PGNTrainerOppositeSide 1]
[%PGNTrainerFlipped 1]
[%PGNTrainerNextButton 1]
[%PGNTrainerMaxDepth 0]
[%PGNTrainerAutoStart 1]
```
The definitions and rules are the same as for the tags but note the presence of the % sign as well as the absence of the quotation marks.

These can be chained together. As an example, if you wanted a study to always randomize **and** flip the board, you would put the following command in a single line as a comment at the beginning of the study.

```
[%PGNTrainerRandomize 1][%PGNTrainerFlipped 1]
```

Additionally, just like the PGN tag above, the MoveColor tag can be used at the start of any chapter. The commands are:
```
[%MoveColor b]
[%MoveColor w]
```


> [!IMPORTANT]
> There are a few points to know with using embedded commands in Lichess studies:
> 1. Once you click away from the comment (such as going to another chapter), the command will be ***hidden*** and no longer visible. It will still be in data and usable by this app, but no longer visible. 
> 2. Adding a comment with these commands will overwrite any previous commands.  They do not stack.  Therefore, if you want to add more setting defaults, your command will need to include all the desired settings via chaining, not just the latest ones.
> 3. You can still have actual comments at the beginning of the chapter.  Just insert the command in front of any comments.  The command will then be hidden but your comments will still be visible.
> 4. At this time, with the exception of using the "Clear Annotations" option in the chapter options, there doesn't appear to be any way to completely remove the command itself in the data. This is something to consider if you heavily annotate your studies.  If you want to turn off a previously chosen option without using the nuclear "Clear Annotations" option, just put in a new command with a value of zero.  For example, if you had set a chapter previously to always randomize and you no longer want that as a default, you can just put the following command in the comment field at the beginning of the chapter:
> ```
> [%PGNTrainerRandomize 0]
> ```
> This change will be active the next time you select the study. In this example, the randomize option will no longer automatically be turned on.

## Troubleshooting ##
### No studies available ###
If there are no studies for a given user you will see the following message. 

![Screenshot - Lichess No Studies Available](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//src/components/lichess/screenshots/no-studies-available.png)

To resolve this, create a study and set it to public or use a PAT to access private studies.

### Unable to access study ###
If a study is listed but permission for "Share & Export" has been set to "Nobody", you will see the following message when attempting to click on the study to get the chapter list:

![Screenshot - Lichess No Permission to access study](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//src/components/lichess/screenshots/export-permissions-message.png)

To resolve this, go to the study in Lichess and in the options screen, make sure that the permission for "Share & Export" is set to anything *other* than "Nobody".

![Screenshot - Lichess Set Permission to access study](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//src/components/lichess/screenshots/export-permissions-setting.png)

# Settings & Customization

## Custom board color ##
You can specify the exact color you would like for both the light and dark squares via the settings menu. Clicking on either value will display a color picker which you can use to select your color.  Clicking anywhere else will close the color picker.  If you have a specific RGB value in mind, you can simply type or paste it in instead.  

![Screenshot 3 - Color Picker](https://github.com/rodpolako/Chess-PGN-Trainer/blob/main//public/screenshots/screenshot3.png)

## Custom piece sets ##
You can change the piece set by choosing another option from the dropdown. If you are hosting this application on your own server, you can add additional piece sets by following the instructions in the piece-list.js file. 

## Piece speed ##
You can adjust the speed of the pieces via the slider available in the settings menu.  Move the slider towards "slow" to make the pieces move slower and "fast" to make the moves happen nearly instantly.

## Max Depth ##
This setting allows you to limit the length (in terms of ply) of the lines you are drilling against.  Useful when using this app to practice openings and you want to limit just how far the trainer will test you.  Note that this setting is for the **entire set** in the PGN or Lichess Study and **does** change the number of lines/puzzles to be tested if you reduce the depth to the point where lines become duplicates.  If duplicates are found, then the app will only test on the first instance.  You can set a depth between 3 and 49.  This setting applies to all files/studies opened.  If you only want to modify a specific file or study, use the PGN tags described above to override this setting.

## Dark mode ##
Turn this feature on in order to use the application in dark mode.

## Show legal moves ##
By default, whenever you pick up a piece all the allowable squares to move that piece to have a dot.  You can turn off this feature here.

## Play Sounds ##
Turn this on in order to hear sound effects.  Default is off.

## Say Moves ##
**Experimental** - Turn this on to have the computer say the moves. Default is off.

## Display YouTube video in annotation panel ##
By default, the app will automatically embed video in the annotation section when a valid YouTube link is included in the PGN file. Just put in the YouTube link directly in the PGN and the app will automatically display it.  Note that videos will only display on medium or larger screens.  On mobile or small displays it will not be visible. Turn this setting off so that YouTube links will display just like any other link instead if desired.

## Automatically retry failed lines ##
With this setting turned on, the testing will continue until all the puzzles have been completed correctly.  Any failed puzzles will be retested until correct.  Each re-attempt is reported as a separate run in the reporting data. Default is off. 

# References
Built with the help of the following projects:
* [chess.js](https://github.com/jhlywa/chess.js) chess.js is a TypeScript chess library used for chess move generation/validation, piece placement/movement, and check/checkmate/stalemate detection - basically everything but the AI.
* [pgn-parser](https://github.com/mliebelt/pgn-parser): Javascript library to allow reading of a PGN (Portable Game Notation) chess game notation, and providing the result as JSON.
* [chessboardjs](https://github.com/oakmac/chessboardjs/) chessboard.js is a standalone JavaScript Chess Board. It is designed to be "just a board" and expose a powerful API so that it can be used in different ways.
* [lichess-org/lila](https://github.com/lichess-org/lila/tree/master) Lila (li[chess in sca]la) is a free online chess game server focused on realtime gameplay and ease of use.
* [jQuery MiniColors](https://github.com/claviska/jquery-minicolors) A tiny color picker built on jQuery.
* [Bootstrap](https://getbootstrap.com/) Powerful, extensible, and feature-packed frontend toolkit. Build and customize with Sass, utilize prebuilt grid system and components, and bring projects to life with powerful JavaScript plugins.
* [Linkify](https://github.com/nfrasser/linkifyjs) JavaScript plugin for finding links in plain-text and converting them to HTML tags.

# Possible ideas for improvements / features / roadmap

### Visual/UI ###
* Replacing the current board with Chessground.  This would add support for touch/tap moves, better mobile support as well as the ability to draw arrows/circles directly on the board.
* Reporting/Tracking capabilities such as graphs/charts replicating what I'm currently doing in Excel.
* Localisation support to enable the app to be used in different languages.

### Functionality ###
* User data storage to save progress and allow for resuming progress through a set if the browser is closed.
* Add a way to organize all the PGNs I want to test as part of a larger structure so that I would be able to choose from a defined list which includes the info on the PGN file to use along with the desired settings.  This would also include multiple Lichess studies from different sources.
* Connected with the point above, maybe introduce some sort of spaced repetition capability or have the tool automatically drill you from the list based on when last drilled or performance. Look at maybe using the Anki library for this.  Need to work out the data storage situation first.