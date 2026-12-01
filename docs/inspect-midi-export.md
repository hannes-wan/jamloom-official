# Inspect a JamLoom MIDI export before importing it into a DAW

If an imported kit plays piano notes, check the MIDI channel and the instrument assigned by the DAW before changing the arrangement. The public JamLoom 0.1.6 example also lets you check the tempo, bar positions and separate guitar strings without installing JamLoom.

Use the [JamLoom 0.1.6 sample index](https://hannes-software.com/watch/jamloom/) to find the editable MIDI, reference mixes and chord chart. Download the [MIDI file](https://hannes-software.com/assets/jamloom/demos/0.1.6/rock-practice-arrangement.mid) as `rock-practice-arrangement.mid`.

## Read the track layout and timing

Install `mido` into a Python virtual environment with `python -m pip install mido==1.3.3`. Save the following as `inspect_midi.py` and run `python inspect_midi.py rock-practice-arrangement.mid`.

```python
from collections import Counter
from sys import argv

from mido import MidiFile, tempo2bpm

midi = MidiFile(argv[1])
print(f"Type {midi.type}, {midi.ticks_per_beat} ticks/quarter, {len(midi.tracks)} tracks")

for track in midi.tracks:
    tick = 0
    note_ons = Counter()
    for message in track:
        tick += message.time
        if message.type == "set_tempo":
            print(f"  tick {tick}: {tempo2bpm(message.tempo):.2f} BPM")
        elif message.type == "time_signature":
            print(f"  tick {tick}: {message.numerator}/{message.denominator}")
        elif message.type == "marker" or (
            message.type == "text" and message.text.startswith("CHORD | ")
        ):
            print(f"  tick {tick}: {message.text}")
        elif message.type == "note_on" and message.velocity:
            note_ons[message.channel + 1] += 1
    notes = ", ".join(f"ch {channel}: {count}" for channel, count in sorted(note_ons.items()))
    print(f"{track.name or '(unnamed)'}: {notes or 'no note-ons'}; end tick {tick}")
```

The file is Type 1 with 960 ticks per quarter note and ten tracks. The conductor track sets 112 BPM and 4/4 at tick zero. The chord track places Am, F, C and G at ticks 0, 3840, 7680 and 11520. Its section-end marker at tick 15360 gives a four-bar loop boundary.

| Part | MIDI channel shown in a DAW | Note starts |
| --- | --- | --- |
| Bass | 1 | 24 |
| Drums | 10 | 53 |
| Guitar strings 6 through 2 | 2 through 6 respectively | 6, 6, 14, 6, 20 |
| Guitar string 1 | No note starts | 0 |

Mido counts channels from zero, so the script adds one for the usual DAW display. The conductor and chord tracks contain timing and text events. Keep them if your import supports them. The guitar track for string 1 is present but silent in this arrangement.

## Check the DAW import

1. Import all tracks and allow the DAW to read the file tempo. The first chord starts at the first bar, and each chord change lands one bar apart.
2. Assign a General MIDI-compatible kit to the Drums track or map its pitches to your drum instrument. MIDI carries note and timing data, so the chosen instrument determines the sound. Solo the drum track to catch mapping errors before you edit pitches.
3. Keep the guitar tracks separate if you want to edit individual strings. Place the loop end at the MIDI section-end marker. This four-bar MIDI spans about 8.571 seconds at its encoded tempo. The public backing mix and isolated drum MP3s run about 31.571 and 23.571 seconds respectively, so their file ends give different loop lengths.

JamLoom Community Edition includes MIDI and WAV export. A licensed edition is required to save and reopen portable JamLoom project files. This example only reads the exported `.mid` file.

## Play the second half of an eight-bar arrangement

[D Minor Rhythm Handoff](https://hannes-software.com/assets/jamloom/exercises/d-minor-rhythm-handoff.zip) includes an editable MIDI file, a chord chart you can paste into JamLoom Community, and a short practice guide. Watch the [20-second play-along](https://video.hannes-software.com/lessons/jamloom/d-minor-rhythm-handoff-06098127087a.mp4) and add a strum on beats 2 and 4 when bar 5 starts.

If the direct download stalls, download the [JamLoom guide archive](https://codeload.github.com/hannes-wan/jamloom-official/zip/713285fb820b8d9e9b735406fca8fdcead708a6d). Unzip it and open `docs/d-minor-rhythm-handoff.zip` inside.

| Bar | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chord | Dm | B♭ | F | C | Dm | B♭ | Gm | A7 |

Set the DAW to use the file tempo, **96 BPM in 4/4**, and loop bars 1 through 8. Listen to the strumming in the first four bars. When the guitar switches to arpeggios in bar 5, add your own strums on beats 2 and 4. Try letting the A7 in bar 8 ring until it resolves to D minor. You can mute individual guitar strings, bass or drums. We imported the final MIDI into Ardour 9 and verified all eight instrument tracks.

To rebuild the backing in JamLoom Community, paste the text from `chord-chart.txt` into **Practice Library → Import**, preview the chart at 96 BPM and select **Load & practice**. The chart supplies the harmony. Use the accompanying README for the section-specific guitar, bass and drum settings. The three exercise files are shared under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
