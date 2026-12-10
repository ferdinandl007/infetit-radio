# Create and edit music from the Mac CLI

## Set up the standalone CLI

Run these commands from the repository root on an Apple silicon Mac with macOS 15 or later, Xcode with Swift 6.2 or later, Python 3, and CMake.

```sh
python3 Scripts/install_models.py --cli
music="$HOME/.local/bin/vibeplayer-music"
"$music" --help
```

Setup builds the CLI and the SheetSage2 transcriber. It downloads and verifies roughly 4 GB of weights, the YuE2 model spec, and the Metal runtime. It also fetches the Xcode Metal toolchain if it needs it to build the transcriber.

Rerun the same command to resume downloads. Setup reuses verified weights in `~/Library/Application Support/YuE2NativeAssets` and any existing compatible native runtime. Once setup finishes, transcription and rendering run locally.

## Use a recording as a melody reference

First turn a recording into editable ABC notation, then use it to guide a new arrangement.

```sh
"$music" transcribe reference.m4a --out melody.abc
"$music" render --score melody.abc --style "acoustic soul, brushed drums, upright bass" \
  --seconds 20 --out melody-preview
```

Check the notes in `melody.abc` before rendering. If SheetSage2 reports that a note cannot be represented on the decoded subbeat grid, try a shorter excerpt with a clear lead melody or supply an ABC score directly.

Open `melody-preview/song.wav` to check how closely the take follows the melody. YuE2 uses the score as a guide and can vary the notes and timing. The `score.abc` in the output directory is a copy of the supplied guide for that take. Leave out `--seconds 20` for a longer take and choose a fresh output directory.

For sung vocals, add `--lyrics lyrics.txt` with the words you want sung and describe the voice in `--style`, for example `"acoustic soul, warm breathy alto"`. Transcription extracts notes and timing. Speaker selection and voice cloning from a recording are unavailable.

The Mac development build can use a recording as the opening context for a remix in **Create → Reference** with the [optional reference encoder](../Packages/YuE2Kit/README.md#reference-recordings-on-mac). In the Mac App Store build, use **Create → Melody → Open ABC** to import a score from the standalone CLI.

## Compose and revise

```sh
"$music" render --lyrics lyrics.txt --style "intimate piano pop" --seed 42 --out first-take
cp first-take/score.abc revised.abc
# Edit revised.abc before rendering the next take.
"$music" render --score revised.abc --lyrics lyrics.txt \
  --style "intimate piano pop" --seed 42 --out revised-take
```

For a new song, omit `--score` so YuE2 writes the score. To change the arrangement while keeping the melody, keep the score and lyrics fixed and change the style. To edit the melody itself, copy the score and change only the intended bars. Keep previous takes and listen to the affected passage before accepting the change. A fixed seed helps compare takes. `--seconds` sets a duration ceiling and `--steps` sets synthesis steps.

Successful commands emit a JSON object to standard output with absolute paths. Render directories contain `song.wav` and `score.abc`, and the JSON includes the seed as a string. Choose a fresh output path for every take. To continue in VibePlayer, open the ABC from **Create → Melody → Open ABC**. To hear a CLI take in the app, open its WAV through the Library's audio file action.

Use `--native-assets DIRECTORY` or `--reference-assets DIRECTORY` with an existing custom model or transcriber location.

## Use the command included with the Mac app

In infetit radio, download the music model in **Create**, then go to **Settings → Copy Help Command**. The app's `--music-cli status` checks model readiness. Its `--music-cli render` reads a JSON request from stdin and writes a WAV to stdout. Pass existing ABC notation in the request's `score` field. Use the standalone CLI above to transcribe a recording.

**Settings → Install Skill…** installs the VibePlayer Music skill for Codex or Claude Code.
