# osu! Universal Offset & Audio Latency Finder

An AI slopped tool that measures your audio latency to calculate what your osu! Universal Offset should be.

## Live Tool

[Open the Offset Finder](https://auralisrei.github.io/osu-universal-offset-finder/) 

### What It Does

It reads your system's `baseLatency`, `outputLatency`, and `active sample rate (Hz)` using the Web Audio API to give you an immediate starting offset.
In addition you can also tap with keyboard to the metronome (60–180 BPM) and measures your tapping offset using your preferred keybinds.
Full-Chain Delay Measurement: Captures the combined delay of your OS audio buffer, external DAC/wireless headset transmission, and keyboard input latency using hardware event timestamps `(e.timeStamp)`.
Real-Time Stats: Calculates the Median, Mean, and Jitter (±SD) across your last 5, 10, 20, or all taps.

### How to Use It

1. Open the website and click "Start Beep Loop".
2. Check the `output latency` for a quick baseline (`base latency` is just browser delay), or tap along to the beep using your chosen key for a few beats to account for wireless/hardware delay.
3. Take the resulting offset, inverse the sign and enter it into osu! (Example: Output Latency=40ms, osu! universal offset=-40ms).
4. Verify on a well-timed ranked beatmap with hitsounds turned off (optional, if the offset is big then it is recommended to turn hitsounds off).

This is an unofficial tool and is not affiliated with or endorsed by osu! or ppy Pty Ltd.
