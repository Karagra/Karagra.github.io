# VoxelMon website

The site at https://karagra.github.io/: home page, news and gallery. The privacy policy, terms of service and server terms are in [voxelmon-legal](https://github.com/Karagra/voxelmon-legal) (https://karagra.github.io/voxelmon-legal/).

## Adding a news post

1. Add a file `posts/YYYY-MM-DD-some-name.md`:

   ```
   ---
   title: VoxelMon 0.3.3 is here
   tag: Update
   image: assets/post-0-3-3.jpg
   summary: One line shown in the news list.
   ---
   Paragraphs, ## headings, - lists, **bold** and [links](https://...).
   ```

2. Put its picture in `assets/`.
3. Run `python3 build.py`, then commit and push. The site updates in a minute or two.

`build.py` writes `index.html`, `blog.html`, `gallery.html` and each `blog-*.html`; don't edit those by hand. Gallery pictures are listed in `GALLERY` in `build.py` (each `assets/gallery/<name>.jpg` with a `<name>-thumb.jpg`).
