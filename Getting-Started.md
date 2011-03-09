Let's make some beats.

First, [install BEATS](https://github.com/jstrait/beats/wiki/Installation).

Next, we'll need some sound files we can use for drum sounds. For this tutorial, download the Casio SA-20 drumkit from the BEATS website: [[http://beatsdrummachine.com/casio_sa20_drum_sounds.zip]]. Unzip the files into a new folder.

## The Most Basic Thing That Works

Create a new file in the same folder as the drum sounds you just downloaded. Call it something like `song.txt`. Open it in a text editor and type the following. (Make sure you indent the lines properly).

    Song:
      Flow:
        - Verse

    Verse:
      - bass.wav:  X...X...X...X...

This is about the most minimal song you can create. To turn it into a Wave file, run the following from the command line:

    beats song.txt song.wav

If BEATS ran successfully, it should print something like the following:

    0:02 of audio written in 0.052459 seconds.

There should now be a file called `song.wav` in the current directory. Play it in whatever media player you like. Pretty sweet!

## Changing the Tempo

By default, beats will play at 120 beats per minute. You can also specify your own tempo in the song header. This will play faster:

    Song:
      Tempo: 200
      Flow:
        - Verse

    Verse:
      - bass.wav:  X...X...X...X...

And this will play more slowly:

    Song:
      Tempo: 60
      Flow:
        - Verse

    Verse:
      - bass.wav:  X...X...X...X...

## Adding More Tracks

That four-on-the-floor bass rhythm is nice, so let's build on top of it. To add a snare drum and a hi-hat, just add two more lines to the `Verse` pattern:

    Song:
      Tempo: 120
      Flow:
        - Verse

    Verse:
      - bass.wav:       X...X...X...X...
      - snare.wav:      ....X.......X...
      - hh_closed.wav:  X.X.X.X.XX.XXXXX

## Repeating Patterns

You can repeat patterns in the flow. Add `x4` to repeat the verse four times.

    Song:
      Tempo: 120
      Flow:
        - Verse:  x4

    Verse:
      - bass.wav:       X...X...X...X...
      - snare.wav:      ....X.......X...
      - hh_closed.wav:  X.X.X.X.XX.XXXXX

## Adding a New Pattern

Now let's add another pattern. Call it `Chorus`. Don't forget to add it to the flow. Notice the optional bar line used to separate the two measures in the new pattern.

    Song:
      Tempo: 120
      Flow:
        - Verse:  x4
        - Chorus: x4
    
    Verse:
      - bass.wav:         X...X...X...X...
      - snare.wav:        ....X.......X...
      - hh_closed.wav:    X.X.X.X.XX.XXXXX
    
    Chorus:
      - bass.wav:         XXXXXXXXXXXXX...|XXXXXXXXXXXXX...
      - snare.wav:        ....X.......X...|....X.......X...
      - hh_closed.wav:    XXXXXXXXXXXXX...|XXXXXXXXXXXXX...
      - conga_low.wav:    X.....X.X..X....|X.X....XX.X.....
      - conga_high.wav:   ....X....X......|................
      - cowbell_high.wav: ................|..............X.