> **Version History:**
> 
> Introduced in v2.0.26

sleek supports [Markdown](https://en.wikipedia.org/wiki/Markdown) formatting in todo descriptions. Format your todos with **bold**, *italic*, links, and more.

## Supported Features

sleek renders all markdown features provided by [react-markdown](https://remarkjs.github.io/react-markdown/), including:

- Text formatting: bold, italic, strikethrough
- Lists, code blocks, blockquotes, headings
- Links (see below)
- Tables

## Links

Both bare URLs and markdown links work:

```
Visit https://example.com
Or use [link text](https://example.com)
```

### Supported Protocols

- **Web**: `http://` and `https://`
- **Files**: `file:///path/to/file`
- **Apps**: `joplin://`, `cbthunderlink://`, and other custom protocols

Click the open icon (↗️) on any link to open it in the appropriate handler.
