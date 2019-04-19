### Alpha 0.8 Guide

This is the guide for gamemasters (by default assigned to those that set up the Fecht).

## Beginning and ending a Fecht.

Basically, a Fecht can be hosted on any given text channel via the command: `!fechtstart`.  When a fecht is hosted, certain chat functions are locked and the chat channel operates in a special game mode. To stop hosting a fecht under that given channel, use `!fechtstop`. You can use this approach to restart a new fecht within the same channel as well.

WARNING: I did not lock this command so it's available for everyone/anyone to use. (Be careful/polite not to kill off any game currently in progress unless you get persmission from the GM or something!).

### Setting up Sides

This is optional. By default , the `!fechtstart` creates a new Fecht with 2 default sides named `Side A` and `Side B`.  To reconfigure the sides available for joining, supply a JSON-parsable (javascript) String array to the `!sides` command like so:

`!sides ["Players", "Monsters"]`

You can assign 1 or more sides as you wish, or even set it to any empty array `[]`. It's up to you.

By default, all Sides available for joining by anyone is shown only in the first board entry typically. To re-reveal it, you can use the `!sides` command standalone. 

 To hide all other empty Sides for shortened display, use `!sides-hide`. To also clean up any user character states (invalid users/invalid/mispelled/unused character handles, etc.) in the backend database storage/memory that happens to no longer belong to any listed Sides, you can use `!sides-purge`.

### Setting up Phases

Phases are means of advancing the game through various stages and will be used as a primary means of managing how manuevers (ie. user actions) are resolved based on various settings. The settings/examples will be covered in a seperate document.

### Advancing the game

As of now, in order to advance the game forward, the GM has to manually set up turns for any given player using @<User> mentions. @<User> mentions can include an additional character-handle to represent a character under the user's control , such as `@<User>:some-custom-character-handle`.




