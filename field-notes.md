# Field notes: loom vibration logging, Hall A to C

Written for interns by the maintenance engineer at Tantuvi Textiles (fictional). September 2026.

## The logger

- A technician carries a handheld logger with a small magnetic accelerometer on a round.
- At each loom they place the sensor on the sley bracket, drive side, and record **2 seconds** of vibration.
- The logger saves one mono WAV file per recording. Each sample is a signed 16-bit integer.
- The sensor range is **plus or minus 8 g**. So **4096 counts = 1 g**. Divide counts by 4096 to get g.
- The logger is meant to record at **2000 samples per second**. The real rate is always written in the WAV header. Trust the header, not this note.
- After the round, the technician looks at and listens to the loom, then types a condition into the log sheet. The log sheet is `loom_recordings_sep2026.csv`.

## What the looms should look like

All 24 looms in this survey are the same model. They run at about **600 picks per minute**, which is about **10 beats per second (10 Hz)**.

| Condition | What the technician notices | What you may see in the signal |
| --- | --- | --- |
| normal | Steady beat, no odd noise | A clear peak near 10 Hz. Ringing of the frame after every beat-up. |
| bearing_wear | Fast ticking or a dry grinding noise on top of the beat | Extra short, sharp bursts much faster than the beat. More energy at high frequencies. |
| belt_slip | Loom sounds slower and uneven. Squeal at start-up. | The running speed drops below 10 Hz and wanders from beat to beat. |
| misalignment | The whole frame shakes. Coupling feels warm. | A strong component at **twice** the running speed (about 20 Hz), sometimes three times. |

Other things in every recording:

- A small **50 Hz** hum from the mains supply. It is not a fault.
- Some background noise from the neighbouring looms.

## Which recordings to use

Apply these rules, in this order. Log every recording you drop and the rule that dropped it.

1. Ignore any WAV file that has no row in the log sheet.
2. Drop a row if its WAV file does not exist.
3. If two files are byte-for-byte identical, keep the one with the earlier `recording_id` and drop the other. (The logger sometimes uploads a file twice.)
4. Drop a row with no condition typed in. Keep a list of these recordings: you will predict them at the end.
5. Drop a recording if the sensor was disconnected: the signal is almost flat (standard deviation below **0.01 g**).
6. Drop a recording if the sensor saturated: **3 or more samples in a row** sit at the 16-bit limit (32767 or -32768).

Technicians type conditions in many spellings. Map every spelling to one of these four labels: `normal`, `bearing_wear`, `belt_slip`, `misalignment`.

## Please do not

- Do not use the `note` column as a model input. Notes are typed after the technician has already decided.
- Do not change the WAV files. Fix problems in your code and write them down.
