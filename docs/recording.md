# Recording the demo GIFs

With the stack up, `PW_DIR=<dir with playwright-core> node scripts/capture.mjs` writes the collapsed
and expanded dock, one answered question and the raw recording to `media/` and `.work/video/`
(both gitignored; the question needs `OPENAI_API_KEY` in the environment of `up.sh`).
`.work/video-start.txt` holds the second at which the dashboard is ready.

The article GIFs crop the dock corner out of that 1440x900 recording at 704 px wide, speed up
the waiting with `setpts`, and hold the last frame for 5 s. Pick the trim points from a contact
sheet of the recording; the ones below are from one run:

```bash
ffmpeg -i .work/video/<file>.webm -filter_complex "\
[0:v]trim=16.3:19.7,setpts=PTS-STARTPTS[a];\
[0:v]trim=19.7:26.0,setpts=(PTS-STARTPTS)/2[b];\
[0:v]trim=26.0:28.5,setpts=PTS-STARTPTS[c];\
[a][b][c]concat=n=3:v=1,fps=10,crop=880:720:560:172,scale=704:-1:flags=lanczos,\
tpad=stop_mode=clone:stop_duration=5,split[s0][s1];\
[s0]palettegen=stats_mode=diff[p];[s1][p]paletteuse=dither=bayer:bayer_scale=4:diff_mode=rectangle" \
dock.gif
```

Check the last frame before using a GIF: the full answer and the input box must be visible.
