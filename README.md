# fix-audio-balance

A tiny macOS command-line tool that detects and fixes left/right volume imbalance across all audio output devices.

## The Problem

macOS sometimes silently drifts the left/right stereo balance of audio devices — especially after sleep/wake cycles, Bluetooth reconnects, or display changes. This results in audio playing louder in one ear than the other, which can be surprisingly hard to notice and annoying once you do.

## What It Does

`fix-audio-balance` scans every audio output device on your Mac, compares the left and right channel volumes, and equalizes any that differ — setting both channels to the louder of the two.

```
$ fix-audio-balance
OK    [MacBook Pro Speakers]: balanced at 50.0%
Fixed [WH-1000XM5]: L 62.0% / R 45.0% -> balanced at 62.0%
----------------------------------------
Done! Fixed 1 audio device(s) with imbalanced stereo volume.
```

## Install

```bash
# Option 1: Download and run directly
curl -fsSL https://raw.githubusercontent.com/erain/fix-audio-balance/main/fix-audio-balance -o /usr/local/bin/fix-audio-balance
chmod +x /usr/local/bin/fix-audio-balance

# Option 2: Clone and symlink
git clone https://github.com/erain/fix-audio-balance.git
ln -s "$(pwd)/fix-audio-balance/fix-audio-balance" /usr/local/bin/fix-audio-balance
```

No dependencies — it's a self-contained Swift script using only the CoreAudio framework that ships with macOS.

## Usage

```bash
fix-audio-balance
```

That's it. Run it whenever your audio sounds off, or set up a cron/launchd job to run it periodically:

```bash
# Run every 10 minutes
crontab -e
# Add: */10 * * * * /usr/local/bin/fix-audio-balance > /dev/null 2>&1
```

## Requirements

- macOS (any recent version with Swift runtime)
- No Xcode or compilation needed — runs as an interpreted Swift script

## License

MIT
