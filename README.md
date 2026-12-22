# html_examples

A small collection of HTML examples for learning and reference.

## Contents

- `index-cats.html` — **CatPhotoApp**: a complete HTML page built following the
  freeCodeCamp HTML tutorial. It covers semantic page structure (`main`,
  `section`, `footer`), headings, paragraphs, links, images with `alt` text,
  unordered and ordered lists, the `figure`/`figcaption` elements, and a form
  with radio buttons, checkboxes, a text input and a submit button.

## How to view

Just open `index-cats.html` in any web browser — no server or build step needed.
The page loads its photos from the freeCodeCamp CDN and its form points to the
tutorial endpoint, so an internet connection is needed for those parts. To
serve it locally instead:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index-cats.html`.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
