# TROGUE
TROGUE is a turn-based dungeon-crawling role-playing game written in BASIC for the Tandy TRS-80 Model I/III.  It is very heavily based on the classic game Rogue written for Unix terminal systems by Michael Toy and Glenn Wichman around 1980.  It also includes a few hat tips to the Dungeon Crawler Carl series by Matt Dinniman.   My college roomate and I spent many hours playing the PC version of Rogue in 1987, so I always wanted to try my hand at a version for TRS-80.

![Gameplay](assets/TrogueTrailer.gif)

## Features

- 25-level dungeon with randomized rooms, tunnels, doors, and stairs.
- Hidden doors, traps, and rooms that are fully and partially visible.
- Turn-based movement like the original Rogue, with arrow key and home row controls,
   diagonal movement, and fast running.
- Full complement of monsters with different strengths and movement
- Swords, spears, arrows, and wands to vary your attacks, and different armors to
  give you defense.
- Scrolls, potions, and food to help - or hurt.

## Installation

This game requires a 48K model I or a model III - only tested in the [trs80gp](http://48k.ca/trs80gp.html) emulator so far.  To install, simply download the [TROGUE.DSK](./TROGUE.DSK) file for the model I or the [TROGIII.dmk](./TROGIII.dmk) file for the model III, insert it into a drive slot under trs80gp, then start BASIC in the emulator.  You can hit Enter on files and memory, then run the command:

`RUN "TROGLOAD/BAS"` 

## Considerations

Memory is a little tight on this game, so if you end up with an Out Of Memory error you can try answering 1 to the HOW MANY FILES? prompt when you start basic. You can still just hit ENTER on the MEMORY SIZE? prompt, as that is adjusted in the program.

The program is written in BASIC, and split into 2 parts.  TROGLOAD.BAS is run first, which reads in the room layouts and then puts some machine language code into memory.  It then executes the command:

`RUN "TROGUE/BAS"`

Loading the 2nd program from disk is the longest part of the process - it takes about 1 min 20 sec for that, and then another 45 seconds or so to finish populating the monsters and items before play can begin.

If you want to start faster, you can paste [TROGLOAD.BAS](source/TROGLOAD.BAS) into the emulator from the Edit menu and run it.   It will fail when it tries to launch TROGUE.BAS from the disk, but you can type NEW and then fast-paste it from the Edit menu and run it.  That cuts the load time to about 15 seconds and gets the game interactive in about 50.

## Single-file version for web emulators
[TROGWEB.BAS](source/TROGWEB.BAS) is TROGUE.BAS and TROGLOAD.BAS combined into one program, for Level II emulators with no disk drive (such as TRS80 Player), where TROGLOAD's `RUN "TROGUE/BAS"` gives a UL error. Load or paste it, answer ENTER at MEMORY SIZE?, and type RUN. It sets up the room layouts and machine-language code, then deletes its own loader lines and starts the game.

## Source
In addition to TROGLOAD.BAS and TROGUE.BAS, there is TROGSRC.BAS, which is just TROGUE.BAS with some additional comments left in for clarity.  Since memory is tight they are stripped out of the running code.

## Game Design Notes
Since the TRS-80 Model 1 has a 64x16 screen getting the room layouts to fit along with a message line at the top and status line at the bottom was a bit challenging.   Rooms needed to be at least 6x6 (including walls) to be useful, and there needed to be at least 4 rooms on a floor to make it crawl-worthy.  There also needed to be at least a space between rooms to facilitate tunnels.

To accomodate this I divided the 64x14 space into grids that would accomodate either 4,5,6,7, or 8 rooms with spacing around them.  Rearranging the grids came up with 135 different size combinationss that would work.  The program randomly picks which layout to use for each floor, and then creates a random sized room within the min and max of each grid.  That makes the game different every time, even if it happens to pick the same grid size, and it keeps the floor creation within defined limits so that it doesn't have to think for too long to build each floor.

I decided to avoid using the TRS-80 graphic characters in room and hall design, in order to keep it looking close to the originial version that ran on dumb terminals - seen here from the [Roguelike Archive](https://britzl.github.io/roguearchive/):

![Original](assets/original-rogue.png)

vs TROGUE:
![Trogue](assets/trogue-level.png)

Personally I think using regular ascii characters looks cleaner than trying to build the walls and tunnels using the TRS-80 block characters.

