---
name: usb-music-maintenance
description: Audits a USB music drive for junk files and car-stereo compatibility issues, then cleans up. Run periodically after adding new music. For FLAC-to-MP3 conversion use the flac-to-mp3 skill.
---

## What to do

Audit the mounted USB drive the user specifies (default: /Volumes/MUSIC) and report what's found. Then offer to clean based on what the user wants.

## Step 1: identify the drive

If the user hasn't specified a mount point, check what's mounted under /Volumes and ask which drive to use. Confirm it's a FAT32/exFAT USB drive before proceeding — never run cleanup on an internal macOS volume.

```bash
diskutil list | grep -i "external"
ls /Volumes/
```

## Step 2: audit — run all checks in parallel

Check for each of the following and report a summary table:

**Junk files:**
- `._*` AppleDouble sidecar files (macOS metadata, useless on FAT32)
- `.DS_Store` files (macOS folder view data)
- `.Spotlight-V100` index (macOS search index)
- `.Trashes` contents (deleted files not yet purged)
- `.fseventsd` (macOS filesystem events log)

**Compatibility issues:**
- FLAC files present (many car head units struggle with FLAC)
- Folder depth > 2 levels (some head units only browse 2 levels deep)
- Filenames longer than 64 characters (FAT32 long-name compatibility)
- Files per folder > 999 (some head units have per-folder limits)

**Drive health:**
- Total used vs free space
- File count by type

Commands to run:
```bash
# Junk counts
find /Volumes/MUSIC -name '._*' 2>/dev/null | wc -l
find /Volumes/MUSIC -name '.DS_Store' 2>/dev/null | wc -l
du -sh /Volumes/MUSIC/.Spotlight-V100 /Volumes/MUSIC/.Trashes /Volumes/MUSIC/.fseventsd 2>/dev/null

# Compatibility
find /Volumes/MUSIC -name '*.flac' 2>/dev/null | wc -l
find /Volumes/MUSIC -type d 2>/dev/null | awk -F'/' '{print NF-1}' | sort -rn | head -3
find /Volumes/MUSIC -type f 2>/dev/null | awk -F'/' '{print length($NF), $0}' | awk '$1>64' | wc -l
find /Volumes/MUSIC -type f 2>/dev/null | sed 's|/[^/]*$||' | sort | uniq -c | sort -rn | head -5

# Drive space
df -h /Volumes/MUSIC
find /Volumes/MUSIC -type f 2>/dev/null | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -10
```

## Step 3: present findings

Show a clean summary table like this:

| Check | Status | Detail |
|-------|--------|--------|
| AppleDouble files | ⚠ 21 found | Safe to delete |
| .DS_Store files | ⚠ 19 found | Safe to delete |
| Spotlight index | ⚠ 3.5 MB | Can disable and remove |
| FLAC files | ⚠ 184 found | May cause car stereo issues |
| Folder depth | OK | Max 4 levels |
| Long filenames | OK | None over 64 chars |
| Free space | OK | 124.5 GB free |

Then ask the user which actions they want taken.

## Step 4: clean junk files (if user agrees)

```bash
# Remove AppleDouble sidecars
find /Volumes/MUSIC -name '._*' -delete

# Remove .DS_Store files
find /Volumes/MUSIC -name '.DS_Store' -delete

# Disable Spotlight indexing and remove index
sudo mdutil -d /Volumes/MUSIC
sudo rm -rf /Volumes/MUSIC/.Spotlight-V100

# Empty trash
rm -rf /Volumes/MUSIC/.Trashes/*
```

Confirm count of files deleted after each step.

## Step 5: final report

Show a brief summary of what was done and the new drive state (used/free space, file counts).

## Notes

- **Never run on internal macOS volumes** — cleanup commands are destructive
- FAT32 allocation block size is 32 KB — many small files waste more space than expected
- Car head units vary widely; if problems persist after cleanup, use the `flac-to-mp3` skill to convert audio, then check folder structure and filename length
