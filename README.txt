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
