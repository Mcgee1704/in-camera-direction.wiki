## Run the illustrated walk

Use Python 3.11 or newer, FFmpeg and ffprobe. Clone the repository and run the following from its root. Choose a new output directory on a drive with room for the source, preview and temporary render files.

```bash
git clone https://github.com/Mcgee1704/in-camera-direction.git
cd in-camera-direction
python3 examples/render_synthetic_walk.py ../walk-comparison
python3 scripts/video_script_injection.py verify-export ../walk-comparison/finished.mp4 --size 480x270 --fps 24 --duration 5.5
```

Open `reference.mp4` and `finished.mp4` in the output directory. Watch the virtual camera turn toward the clock tower. Listen for the short tone that stands in for a private production note. The edited soundtrack keeps the underlying ambience through that interval. [Example, previews and measurements](https://github.com/Mcgee1704/in-camera-direction/blob/main/docs/synthetic-example.md)

## Try your own material

Keep originals in their own folder. Decide which media, transcripts or scene descriptions each assistant may receive. The renderer needs access to the selected originals. A planning assistant can work with an approved description and source times. Continue with [[First cuts and revisions]] for the versioned preview commands.
