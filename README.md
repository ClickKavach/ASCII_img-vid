ClickKavach ASCII

An interactive, single-file HTML5 Canvas web app that transforms any image or video into a glowing ASCII particle portrait with a 3D Globe → Blast → Assemble intro animation.

Features

Image & Video Support: Upload any photo (.jpg, .png, .webp, etc.) or video (.mp4, .webm, .mov, etc.) to render it as live ASCII characters in real time.

3-Stage Intro Sequence:

Globe Phase: Particles gather into a rotating 3D sphere.

Blast Phase: The sphere explodes outward across the canvas.

Assemble Phase: Particles smoothly fly back into place to form your uploaded image or video.

Interactive Mouse Hover: Move your cursor over the ASCII portrait to gently nudge the particles without clearing holes in the image.

Glossy Wine-Red & Beige UI on Pure Black: Styled with a deep burgundy glassmorphic header/controls, warm beige typography, and a pure #000000 background.

Custom Logo: Includes a glowing stylized "V" browser SVG logo (Vsvg.svg).

Zero Dependencies: Runs entirely in the browser from a single Ascii.html file.

Project Structure

ASCII/
├── Ascii.html   # Main application (HTML, CSS, and JavaScript)
├── Vsvg.svg     # Custom "V" web logo / favicon
└── README.md    # Project documentation


How to Run

Open the ASCII folder.

Double-click Ascii.html to launch it in any modern web browser (Chrome, Edge, Firefox, Safari).

Click Upload Image or Upload Video at the bottom.

Watch the Globe → Blast → Assemble animation, then move your cursor over the canvas to interact.

Controls

Upload Image: Select an image file from your device.

Upload Video: Select a video file (loops automatically and plays muted).

Play / Pause Video: Toggle playback when in video mode.

Replay Intro: Restart the Globe → Blast → Assemble sequence.

Hover: ON / OFF: Enable or disable the interactive mouse hover effect.

Quick Customization

Open Ascii.html in a code editor and tweak these constants inside the <script> tag:

Variable

Default

Description

BRIGHTNESS_BOOST

1.65

Boosts particle RGB brightness (1.0 = normal, higher = brighter).

IMAGE_GAP

8

Spacing between ASCII characters for images (lower = sharper detail).

VIDEO_GAP

10

Spacing between ASCII characters for videos (higher = smoother FPS).

GLOBE_DURATION

2600

Duration of the rotating 3D globe phase (in milliseconds).

BLAST_DURATION

1800

Duration of the outward blast phase (in milliseconds).

mouse.radius

90

Radius of the interactive hover area around the cursor.

Performance Tips

For HD or large videos, increase VIDEO_GAP to 12 or 14 for smoother playback.

Reducing or disabling ctx.shadowBlur inside animate() significantly improves frame rate on lower-end devices.

License

Free to use, modify, and share.
