A history of Beats:

Version 1.3.0
=============
* Songs can be swung (either by 8th note or 16th note), using the new Swing declaration in the song header.
* Support for fractional tempos, such as 100.5
* Bug fix: When you run the beats command with no arguments, it now displays the help screen, rather than an error message.


Version 1.2.5
=============
* Tracks that start with a `|` no longer cause an error in Ruby 2.0.0 and 2.1.0.
* Additional Wave file formats can now be used as samples, due to upgrading to WaveFile 0.6.0 behind the scenes:
  * 24-bit PCM
  * 32-bit IEEE Float
  * 64-bit IEEE Float

Version 1.2.4
=============
* Now fully supports MRI 1.9.3
* Now supports 32-bit PCM Wave files, due to upgrading to WaveFile 0.4.0. Previously, only 8-bit and 16-bit PCM files were supported.


Version 1.2.3
=============
* Bug fix: You can now use `~` in sound file paths, and it will correctly expand to your home folder. (At least on UNIX OSes, I'm not sure if that works on Windows).
* The new `--path` option allows setting the base path from which relative sound file paths are searched for.


Version 1.2.2
=============
* Bug fix: Compatibility issues with Windows. Thanks to Luis Lavena for mentioning the problem and how to fix it.
* Bug fix: Return the correct status code when Beats terminates, to improve scriptability.


Version 1.2.1
=============
* You can use the `|` character to represent bar lines in a track rhythm. This is optional, but often makes longer rhythms easier to read.
* The "Structure" section of the song header is now called "Flow". (You can still use "Structure" for now, but you'll get a warning).
* A pattern can contain multiple tracks that use the same sound. Previously, Beats would pick one of those tracks as the 'winner', and the other tracks wouldn't be played.
* Bug fix: A better error message is displayed if a sound file is in an unsupported format (such as MP3), or is not even a sound file.



Version 1.2.0
=============
* Major performance improvements. Up to 19x faster.


Version 1.1.0
=============
* Performance improvement: about a 2x speedup. (When using the -s option, no speedup).
* Added support for a Kit section in song headers.
* Improved error messages displayed when song files have errors.


Version 1.0.0
=============
* Initial version
* Support for using 8 or 16-bit, mono or stereo sounds.
* Support for the -s option, which saves each track to a separate file.
* Support for the -p option, which only generates a single pattern.