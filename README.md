# FrameSync v0.1.0

A read-only waveform alignment tool for filmmakers comparing camera scratch audio with production sound, or two camera recordings. FrameSync estimates a constant relative offset from **your local media**. It will not synchronize, transcode, move, rename, or overwrite the media itself. It does not modify your editing timeline.

## Install or run

Requirements: Python 3.10+, NumPy 1.24–2.x, and FFmpeg on PATH for common video/audio containers. Uncompressed PCM WAV has a limited built-in fallback if FFmpeg is not installed. No API keys, accounts, cloud uploads, or internet are used at runtime.

From the extracted source directory:

```
python -m pip install .
python -m framesync --help
python -m framesync reference.mov target.wav --fps 24000/1001
```

If you have cloned or extracted the source and NumPy is already installed, run directly from that folder without installing the package.

### Export a report

```
python -m framesync "Camera A.mov" "Recorder.wav" --fps 25 --json alignment.json --csv alignment.csv
```

Output paths must not exist. No existing report is overwritten. The same report is printed to stdout. Both MATCH and HOLD generate reports if requested. Exit codes: 0 MATCH, 2 HOLD or invalid command usage (argparse prints its error), 1 decoding/runtime failure.

### Compare a specific section

```
python -m framesync long_reference.mov camera_clip.mov --reference-start 120 --target-start 10 --duration 90 --min-overlap 5 --fps 24
```

By default the first 180 seconds of each input are decoded; choose a different window to look for matching material. Maximum 300 seconds per input. An optional absolute lag bound applies to the **decoded comparison windows**, not absolute clip placement. Example: `--max-lag 20`. Alternate audio tracks are selectable using zero-based `--reference-stream` and `--target-stream`.

### Desktop interface (optional)

```
python -m framesync --gui
```

Requires Tkinter and a graphical display; choose reference/target files, window starts, duration and FPS, then Analyze. The UI uses the same analysis engine and can save JSON or CSV without overwriting existing files. Advanced stream selection, overlap and lag controls are CLI-only. Windows Python normally includes Tk; on Linux the distribution's Python/Tk package may be needed. No executable installer is included.

## Understand results

- **Reference** is the anchor recording.
- **Target** is the other recording.
- **Positive** target audio-origin offset means its sound starts later than the reference. Negative means earlier. If the reference window begins at 10s, the target window at 2s, and the matched relative lag is +3s, the estimated full audio-origin offset is **+11s** (3 + 10 - 2).
- `MATCH`: strong distinct correlation, sufficient common overlap, and consistent correlation over both halves of that overlap.
- `HOLD`: no recommended offset; the signal was insufficient, weak or ambiguous. Diagnostic candidate fields may exist to support review, but are **not** suggested placements.
- Correlation is normalized from -1 to +1; negative values reflect polarity inversion. Peak margin compares the best absolute peak with the strongest competitor more than 25 ms away. These are **heuristics, not calibrated confidence probabilities**.
- The optional FPS estimate rounds an accepted audio offset to the nearest frame, retaining the residual in seconds. It is not imported into Resolve, Premiere, or any other editor.

The report is audio-origin-relative, not a container timecode calculation. Check actual audio/video stream start PTS, encoder delay and sync at the head and tail before applying it to a clip. Media with delayed/missing audio or differing timecode origins needs manual verification. Analyze separate windows to detect possible recorder clock drift; this version does not calculate or correct drift.

## Implementation and safety

Audio is decoded locally to bounded, mono 2 kHz PCM (default, analysis only). FFT cross-correlation efficiently proposes time shifts; overlap-specific mean/energy normalization handles volume and DC changes. At least 3 seconds and 35% of the shorter waveform must overlap by default. The match must exceed the correlation threshold (0.55), be distinct from another peak (margin 0.12), and pass both halves (0.35 in the same polarity). A peak at an explicit lag limit is held. Silence, unrelated and repeating sounds are held. Parameters are locked to conservative defaults except the supported CLI window/rate/overlap options.

Support is deliberately limited to local files and a whitelist of common non-playlist FFmpeg demuxers. FFmpeg has restricted file/pipe protocols. Use only trustworthy media and current FFmpeg builds. Never force a match from weak evidence.

Source bytes are never written by FrameSync. Reports use exclusive creation. Analysis uses finite windows to limit memory and computation. WAV fallback handles common 8/16/24/32-bit integer PCM; FFmpeg is preferred for reliable resampling/downmix and other formats.

## Verification

```
python -m unittest discover -s tests -v
```

Tests use generated non-musical random noise, mathematical test tones, and locally synthesized video with attached test audio. They cover positive/negative/zero offsets, amplitude/DC/noise changes, polarity inversion, ambiguous repeats, unrelated signals, silence, short/partial matches, search limits, native-rate WAV fallback, FFmpeg video extraction, explicit windows, CLI reports, source-byte integrity, no report overwrite and malformed input. Windows/Linux CI configuration is supplied; no hosted run is claimed until verified. The release candidate was tested on Linux/Python 3.12 using synthetic media. Real productions, macOS, Windows GUI, actual timecode, codec diversity and sync with heavy room echo need additional verification.

## License

No public reuse license is included with this source release. A public repository is not itself a software license.
