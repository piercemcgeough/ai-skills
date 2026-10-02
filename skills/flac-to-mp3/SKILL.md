---
name: flac-to-mp3
description: Converts FLAC files to 320kbps MP3 on a specified drive or directory, preserving folder structure and audio tags. Requires ffmpeg (brew install ffmpeg). Keeps originals until user confirms the MP3s work correctly.
---

## What to do

Convert FLAC files to MP3 for maximum car stereo compatibility. Always keep the original FLACs until the user has confirmed playback works — they are the highest-quality originals.

## Step 1: confirm prerequisites

Check ffmpeg is installed:
```bash
which ffmpeg || echo "NOT INSTALLED — run: brew install ffmpeg"
```

If not installed, stop and tell the user to run `brew install ffmpeg` first.

## Step 2: identify the target

Ask the user for the drive or folder to convert (default: /Volumes/MUSIC). Confirm it is an external drive — never run on an internal macOS volume.

```bash
diskutil info /Volumes/MUSIC | grep -E "Protocol|Partition Type|Volume Name"
```

## Step 3: count what will be converted

Show the user what they're about to convert before doing anything:

```bash
find /Volumes/MUSIC -name '*.flac' 2>/dev/null | wc -l
du -sh /Volumes/MUSIC 2>/dev/null
```

Report: number of FLAC files, total size of drive used. Ask the user to confirm before proceeding.

## Step 4: convert

Convert each FLAC to 320kbps MP3 in-place (same folder, same filename, `.mp3` extension). Preserve all metadata tags and keep originals.

```bash
find /Volumes/MUSIC -name '*.flac' | while read f; do
  out="${f%.flac}.mp3"
  ffmpeg -i "$f" -ab 320k -map_metadata 0 -id3v2_version 3 "$out" -y 2>/dev/null \
    && echo "OK: $out" \
    || echo "FAILED: $f"
done
```

Track and report:
- How many converted successfully
- Any that failed (report filenames)

## Step 5: verify spot-check

After conversion, confirm a sample of MP3s were created correctly:

```bash
find /Volumes/MUSIC -name '*.mp3' 2>/dev/null | wc -l
find /Volumes/MUSIC -name '*.flac' 2>/dev/null | wc -l
```

Tell the user: **test playback in the car before agreeing to delete the FLACs.**

## Step 6: delete originals (only after user confirms)

Only proceed here if the user explicitly says the MP3s play correctly in the car.

```bash
find /Volumes/MUSIC -name '*.flac' -delete
echo "Done — FLACs removed"
find /Volumes/MUSIC -name '*.mp3' 2>/dev/null | wc -l
du -sh /Volumes/MUSIC 2>/dev/null
```

Report final file count and drive used space.

## Notes

- **Never delete FLACs without explicit confirmation** — they are lossless originals
- 320kbps MP3 is universally supported by car head units; FLAC is not
- If a file fails conversion, it is usually due to a corrupt FLAC — note the filename and skip
- This skill does not clean junk files — use `usb-music-maintenance` for that
