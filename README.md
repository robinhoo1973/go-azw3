# go-azw3

Pure-Go EPUB → AZW3 (KF8) writer and converter. No Calibre, no external
binaries.

This library is derived from the MIT-licensed
[`seapy/kindle-cli`](https://github.com/seapy/kindle-cli) EPUB/AZW3 pipeline
and uses the MIT-licensed [`leotaku/mobi`](https://github.com/leotaku/mobi)
KF8 writer.

## Scope

- EPUB 2/3 parsing: OPF metadata, spine, NCX/EPUB3 navigation, CSS, images, cover.
- KF8/AZW3 generation: chapters, cover/thumbnail, TOC, image embedding,
  footnote/cross-reference position links.
- No external process. No Calibre runtime.

Known limits inherit from the KF8 writer: nested subchapters are flattened,
pre-KF8 Kindles are not supported, and books without text are invalid.

## Usage

```go
book, err := epub.Read("input.epub")
if err != nil {
    return err
}
warnings, err := azw3.Write(book, "output.azw3", azw3.Options{
    Title:  "书名",
    Author: "作者",
    DocType: "EBOK", // or PDOC
})
```

`warnings` contains non-fatal issues such as skipped images or a missing
cover. Conversion failures are returned as errors; there is no fallback to
Calibre.

## Test

```bash
go test ./...
```

Device compatibility still requires a real Kindle acceptance run (cover,
TOC, images, Chinese text, highlights/notes, My Clippings).

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
