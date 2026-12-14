# LIP-SYNC AND DIALOGUE TIMING

## 1. INPUT REQUIREMENTS

Use supplied audio, transcript, speaker labels, and timestamps when available. If only text is provided, create estimated timing and label it as an estimate. Do not claim phoneme-accurate lip-sync from text alone.

## 2. WORKFLOW

1. Identify speakers and dialogue segments.
2. Obtain audio duration and timing (waveform, transcript timestamps, or SRT where available).
3. Break speech into phrase/word timing; use phoneme/viseme alignment only if the data/tooling supports it.
4. Map available visemes or mouth poses to the character rig.
5. Add head, eye, and hand performance without distracting from speech.
6. Check sync in rendered playback.

## 3. MULTI-SPEAKER

Only the active speaker should use strong speaking mouth motion. Listening characters use restrained reactions and maintain eyelines. Track speaker identity and voice asset per line.

## 4. LIMITATIONS

Do not invent a rig's viseme names. If no mouth rig exists, use simple approximate mouth poses or keep the character off-camera during narration. Report the limitation clearly.
