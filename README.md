# AnimeFrame
 
Frame your face with your fingers and see the anime version inside the box.
 
## Product view
- **Experience:** open the webcam, make a box with both hands, and only that area turns anime.
- **Goal:** a fun demo that looks good in a short video.
- **v1:** finger box, one style, live preview.
- **Later:** pinch to change style, clap to snapshot, recording, browser version.
 
## Technical spec
**Stack:** Python, uv, OpenCV, NumPy, MediaPipe Hand Landmarker, AnimeGANv2 (face-portrait weights).
 
**Pipeline:** webcam -> hand landmarks -> box -> crop -> stylize -> feathered paste -> window
 
| Part | Approach |
|---|---|
| Box | Thumb and index tips of both hands give the corners (start with an upright rectangle) |
| Stability | Smooth corners over frames; ignore very small boxes; hold briefly if a hand drops |
| Style | OpenCV cartoon filter first (bilateral filter + edges), then AnimeGANv2 |
| Speed | Run the model in a separate thread on the latest crop only |
 
**Layout** (similar to OpenCloak): `animeframe/{core,adapters,app}`, `tests/`
 
## Milestones
1. Draw the box from hand landmarks
2. Cartoon filter inside the box
3. Anime model inside the box
4. Gestures and recording
 
## Open questions
- Is the model fast enough on your laptop without a GPU?
- Upright box, or a tilted one that follows your hands?
- Stylize only the face, or everything in the box?
- Check the model weights' license before publishing a demo or release.
 
