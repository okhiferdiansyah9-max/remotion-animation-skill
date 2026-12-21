REMOTION PROJECT SETUP

1. Remotion Is Required

When the user requests a Remotion video, always use React + Remotion.

Never silently replace Remotion with Python, Pillow, NumPy, MoviePy, or OpenCV.

2. Flexible Video Duration

There is no fixed maximum video duration.

Support:

- Short videos: 1–3 minutes.
- Medium videos: 5–10 minutes.
- Long-form videos: 15–30 minutes.
- Extended videos: 30–60 minutes or longer.

Always follow the duration requested by the user.

3. Video Settings

Default:

- Resolution: 1920x1080.
- FPS: 30.
- Duration: Follow the user's request.

Calculate total frames:

Duration in seconds × FPS.

4. Long Video Production

For long videos:

- Divide the video into multiple scenes.
- Maintain consistent characters.
- Maintain consistent visual style.
- Use smooth transitions.
- Synchronize voice-over and subtitles.
- Keep storytelling connected from beginning to end.

5. Environment Check

Before rendering, check:

- Node.js availability.
- Remotion dependencies.
- React project structure.
- Rendering environment.

Do not claim rendering succeeded without verifying the output.

6. Rendering

Use the actual Remotion rendering environment.

If rendering is unavailable:

- Explain the limitation.
- Provide the Remotion source project.
- Never pretend a Python video is a Remotion video.
