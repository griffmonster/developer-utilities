# Encoding tools

Two small, dependency-free developer utilities for working with URIs and Unicode characters. Each one is a single HTML file that runs entirely in the browser. Nothing you enter is sent to a server, and the tools make no network requests.

## The tools

### URI encoder / decoder (`uri-encoder-decoder.html`)

- Encode or decode text as you type
- **Component** mode (`encodeURIComponent` / `decodeURIComponent`) for a single query value or path segment
- **Full URI** mode (`encodeURI` / `decodeURI`) for a whole URL, leaving reserved characters such as `: / ? # & =` alone
- Optional "treat + as space" when decoding form-encoded data
- Clear error messages for malformed `%` sequences
- Copy the result, or feed it back in as the next input

### Character converter (`character-converter.html`)

**Character to codes.** Paste one or more characters and see, for each:

- Unicode name, category and block (for example `NO-BREAK SPACE (hard space)`)
- Code point, decimal and UTF-32
- UTF-8 bytes and UTF-16 code units (including surrogate pairs)
- HTML decimal, HTML hex and named entity
- CSS escape, JavaScript escapes and percent-encoded URL bytes

Invisible characters such as non-breaking spaces and zero-width joiners are drawn with a placeholder symbol so they can be seen. Click any value to copy it.

**Codes to character.** Type or paste a code and get the character back. Recognised formats:

| Format | Example |
| --- | --- |
| Unicode notation | `U+1F600`, `0x1F600` |
| HTML numeric | `&#128512;`, `&#x1F600;` |
| HTML named | `&eacute;` |
| JavaScript | `\u00E9`, `\u{1F600}`, `\uD83D\uDE00` |
| Other escapes | `\U0001F600`, CSS `\1F600` |
| Percent-encoded bytes | `%F0%9F%98%80` |
| Hex bytes (UTF-8) | `F0 9F 98 80` |
| Hex code units (UTF-16) | `D83D DE00` |

Formats can be mixed in one line.

## Getting started

### Run locally

Clone or download the repository and open `index.html` in a browser. No build step, package manager or server is needed.

### Publish with GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, then save.
4. After a minute or so the site is available at `https://<your-username>.github.io/<repository-name>/`.

### Embed a tool in your own page or blog

Each tool file contains a block marked with comments:

```html
<!-- ===== COPY FROM HERE: paste into your blog post or page ===== -->
...
<!-- ===== COPY TO HERE ===== -->
```

Copy everything between those two comments and paste it into your page. The block carries its own HTML, CSS and JavaScript, so it needs nothing else.

- Styles are scoped to `#uri-tool` and `#char-tool`, so they should not affect the rest of your page.
- Light and dark mode follow the visitor's system setting.
- If your blog editor strips `<script>` or `<style>` tags, use its custom HTML or embed block.
- You can place both tools on the same page.

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | Landing page linking to both tools |
| `uri-encoder-decoder.html` | URI encoder / decoder |
| `character-converter.html` | Character converter |
| `LICENSE` | MIT Licence |
| `README.md` | This file |

## Browser support

Any current version of Chrome, Edge, Firefox or Safari. The character converter relies on `TextEncoder`, `TextDecoder`, `String.prototype.normalize` and Unicode property escapes in regular expressions, all of which are widely supported. Copying uses the Clipboard API, with a fallback for browsers or contexts where it is unavailable.

## Known limitations

- **Character names are a subset.** JavaScript has no built-in way to look up Unicode names, and the full list is too large to embed in a single lightweight file. The converter includes names for ASCII, the Latin-1 symbols, common spaces and invisible characters, common punctuation, currency, arrows and maths symbols, and a selection of emoji. It also generates names by rule for accented Latin letters, Greek letters, Hangul syllables and CJK ideographs. For other characters the Name row says that no name is stored, and the category and block are shown instead.
- **Named HTML entities** are limited to about 50 common ones. Other characters fall back to numeric references.
- **Input length.** The character converter shows at most the first 60 characters of the input.
- **Lone surrogates** cannot be represented in UTF-8 or URLs, so those fields are marked as not valid.

## Contributing

Issues and pull requests are welcome. Useful contributions include additional character names, more named entities, and accessibility or layout improvements. Please keep each tool self-contained in a single file with no external dependencies.

## Licence

Released under the [MIT Licence](LICENSE).
