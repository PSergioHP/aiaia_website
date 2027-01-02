# aiaia_website

The site at www.aiaia.ch. GitHub Pages serves it from `main`, so merging publishes it.

## Video library

The library is `videos/index.html`. Each video has a short name (`my-video` below) used for its files and its address, `https://www.aiaia.ch/videos/#my-video`.

### Add a video

1. Convert it for the web and make a cover picture. Keep each file under 50 MB: GitHub refuses files over 100 MB, and the whole site must stay under 1 GB. If a file is too big, raise `-crf` or lower the height from 1080 to 720. Commit only the converted file, never the original.

   ```sh
   ffmpeg -i original.mov -vf "scale=-2:'min(1080,ih)'" -c:v libx264 -crf 25 \
     -pix_fmt yuv420p -c:a aac -b:a 128k -map_metadata -1 -movflags +faststart videos/my-video.mp4
   ffmpeg -ss 1 -i videos/my-video.mp4 -frames:v 1 -q:v 3 videos/my-video.jpg
   ```

2. Add this in `videos/index.html`, at the top of its category (each category starts with `<h2 class="cat">`; for a new one, add that heading and a link in `<p class="cats">`), with the real width and height:

   ```html
   <section class="item" id="my-video"><div class="vid"><video controls playsinline preload="none" width="1920" height="1080" poster="my-video.jpg" src="my-video.mp4" aria-label="Title"></video></div>
   <h3>Title</h3><p class="by"><time datetime="2027-01-01">1 January 2027</time>, 2 min</p><p>One or two sentences about it.</p></section>
   ```

   For captions, put `<track kind="captions" srclang="en" label="English" src="my-video.vtt" default>` inside `<video>`.

### Use a video in a blog post

To play it inside the post:

```html
<figure class="vid"><video controls playsinline preload="none" width="1920" height="1080" poster="../videos/my-video.jpg" src="../videos/my-video.mp4" aria-label="Title"></video>
<figcaption>Title. <a href="../videos/#my-video">See it in the video library</a>.</figcaption></figure>
```

To mention it only, link to `../videos/#my-video`.
