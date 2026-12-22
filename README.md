# blog

A simple blog built around [Marmite](https://github.com/rochacbruno/marmite).

Content lives in `content/`: posts in `content/posts/`, pages in `content/pages/`,
images in `content/media/`, and site configuration in `content/marmite.yaml`.

## Build

```bash
marmite content site
```

The static site is generated in the `site/` folder.

## Development

```bash
marmite content site --serve --watch
```

Rebuilds on changes with live reload. Note: the site is published under the
`/blog` base path (see `url` in `content/marmite.yaml`), so generated HTML uses
absolute links like `/blog/...`. To preview it faithfully, serve the `site/`
folder under a matching prefix:

```bash
mkdir -p .preview
ln -sfn ../site .preview/blog
cd .preview && python3 -m http.server 8000
# open http://localhost:8000/blog/
```
