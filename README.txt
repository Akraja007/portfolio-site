HOW TO EDIT
- assets/site/meta.txt            -> name, links, skills, experience, about
- assets/projects/N/meta.txt      -> one folder per project (1, 2, 3 ...). Number order = page order.
  Put cover.jpg / gameplay.mp4 in the same folder, or write a full https:// link.
  Add a project: copy a folder, rename to the next number, edit meta.txt.
  Remove a project: delete its folder and renumber (numbers must have no gaps).
- Missing files are skipped automatically.

HOST ON GITHUB PAGES
1. Upload everything in this folder to a repo (index.html at the root).
2. Settings -> Pages -> Deploy from branch -> main / root.
NOTE: opening index.html by double-click shows the default content only;
meta.txt files are read when the site is served over http(s) (GitHub Pages or a local server).

VIDEO TIPS
- The file name in meta.txt must match exactly (GitHub Pages is case-sensitive: demo.mp4 is not Demo.mp4).
- Use H.264 video + AAC audio. Convert with:
  ffmpeg -i input.mp4 -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart -crf 26 demo.mp4
- Keep files small (under ~25 MB; GitHub rejects files over 100 MB). For long videos, upload to YouTube and use
  video: https://youtu.be/XXXXXXXXXXX in meta.txt.

GALLERY (Amazon-style)
- In each project meta.txt: video lines come first, then image lines. Repeat the line to add more.
    video: https://youtu.be/AAAAAAAAAAA
    video: https://youtu.be/BBBBBBBBBBB
    image: cover.jpg
    image: shot2.jpg
- Videos play inside the site (YouTube embed). Images are files in the same project folder, or full https links.
- One item = no arrows/thumbnails. Missing images are skipped automatically.
