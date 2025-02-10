# art-check-django

## Use it when

You run a site for art buyers and want a face search or detector right on the page: Forgers recycle photographs and portraits. A quick check can raise a flag.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

`{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

## Quick start

- Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- Set `FACESEEK_REF = "YOURCODE"` in settings.
- `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Also worth a look

A hosted face-search site, if you want one: https://faceecho.com

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Written for a real page, kept deliberately small.
