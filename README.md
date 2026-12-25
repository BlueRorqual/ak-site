# akhil-krishnan.com

The home page is `index.html`. Each piece of writing is one Markdown file in `_posts/`.

## Add a piece

1. Create `_posts/YYYY-MM-DD-short-title.md`. The date is the publish date, and `short-title` becomes the address: `akhil-krishnan.com/writing/short-title/`.
2. Start the file with a title and a one-sentence summary, then write below in Markdown:

   ```
   ---
   title: "The title of the piece"
   summary: "One sentence that appears under the title and in link previews."
   ---

   First paragraph.

   ## A section heading

   > A quotation.

   A claim that needs a source.[^1]

   [^1]: The source.
   ```

3. Push the same commit to `main` and `gh-pages`. The site updates in about two minutes.

The home page, the `/writing/` list and `sitemap.xml` update themselves from the files in `_posts/`.

- A piece dated in the future stays hidden, and it does not appear by itself when the date comes. Push on the day.
- This repository is public, so anything pushed to any branch can be read on GitHub. Keep drafts elsewhere until they are ready.

## See it on your computer first

With Ruby installed, run `gem install jekyll`, then `jekyll serve` in this folder, and open http://localhost:4000.
