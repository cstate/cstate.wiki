In a new experimental version of cState, badges are available at `baseURL.example.com/index.svg`.

Inspired by shields.io, suggested by @cbergmann.

Add the following to your `config.yml`:

```yaml
outputFormats:
  svg:
    isPlainText: true
    mediaType: image/svg+xml
```

Change your API code to this:

```yaml
outputs:
  page:
    - html
  section:
    - html
    - rss
  home:
    - html
    - json
    - rss
    - svg
```