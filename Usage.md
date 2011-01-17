Once BEATS is installed, run it from the command line:

    beats [options] INPUT_YAML_FILE [OUTPUT_WAVE_FILE]

If you don't specify an output Wave file, it will default to the input file name but with a `.wav` extension. For example, running BEATS like this:

    beats my_song.txt

...will result in output being written to `my_song.wav` in the current working directory.

Options
=========

<table>
<tr>
<th>Option</th>
<th>Description</th>
<th>Example</th>
</tr>
<tr>
<td>`-p PATTERN_NAME`, `--pattern PATTERN_NAME`</td>
<td>Writes audio for just the named pattern, instead of the normal song flow.</td>
<td>`beats -p Verse my_song.txt my_song.wav`</td>
</tr>
<tr>
<td>`-s`, `--split`</td>
<td>Writes each track in the song to its own separate Wave file, instead of mixing all tracks down to a single file.</td>
<td>`beats -s my_song.txt my_song.wav`</td>
</tr>
<tr>
<td>`-v`</td>
<td>Displays the BEATS version number and exits.</td>
<td>`beats -v`</td>
</tr>
<tr>
<td>`-h`</td>
<td>Displays a list of possible options, and exits.</td>
<td>`beats -h`</td>
</tr>
</table>
