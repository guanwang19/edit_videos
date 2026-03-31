# edit_videos
select/mark pieces and output
What it does:

opens a video
plays and pauses it
lets you mark segments to keep
saves the kept segments to JSON
exports only the kept parts into one MP4 using ffmpeg

Hotkeys:

Space: play/pause
J / L: jump back/forward 2 seconds
A: mark keep-start
D: mark keep-end
Z: undo last keep segment
S: save segment list
E: export kept parts
Q: quit

How to run in VS Code on Windows:

Save the script as video_keep_segments_tool.py
Install Python packages:
pip install opencv-python
Install FFmpeg and add it to PATH
Run:
python video_keep_segments_tool.py "C:\\path\\to\\your\\video.mp4"

I put the code into the canvas as video_keep_segments_tool.py.

A couple of notes:

this script marks pieces to keep, then removes everything else on export
cuts are simplest and fastest when ffmpeg can copy streams directly; if not, the script retries with re-encoding
it is a practical review tool, not a full timeline editor like Premiere or DaVinci

If you want, I can also make a better version with:

a real timeline bar
frame-by-frame stepping
mouse-click marking
save/load project file
audio waveform preview
