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
<td><code>-p PATTERN_NAME</code>, <code>--pattern PATTERN_NAME</code></td>
<td>Writes audio for just the named pattern, instead of the normal song flow.</td>
<td><code>beats -p Verse my_song.txt my_song.wav</code></td>
</tr>
<tr>
<td><code>-s</code>, <code>--split</code></td>
<td>Writes each track in the song to its own separate Wave file, instead of mixing all tracks down to a single file.</td>
<td><code>beats -s my_song.txt my_song.wav</code></td>
</tr>
<tr>
<td><code>--path BASE_PATH</code></td>
<td>Look for song files with relative paths relative to BASE_PATH, instead of relative to the song file's path.</td>
<td><code>beats --path ~/drum_sounds example_song.txt</code></td>
</tr>
<tr>
<td><code>-v</code></td>
<td>Displays the BEATS version number and exits.</td>
<td><code>beats -v</code></td>
</tr>
<tr>
<td><code>-h</code></td>
<td>Displays a list of possible options, and exits.</td>
<td><code>beats -h</code></td>
</tr>
</table>
