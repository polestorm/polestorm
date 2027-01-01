# go*go

A growing family of focused Go libraries and tools for documents, diagrams
and data formats. Each one does one job, does it predictably, and lets you
check every claim we make about it.

## ROADIE principles

A roadie works behind the scenes, doing the heavy lifting so the show runs
on time. That is the job of a library. Every go*go project follows six rules:

- <kbd><b>R</b>eproducible</kbd>: every claim we make about quality, compatibility,
  speed or size links to a public test corpus, the exact commands and a written
  methodology. You can re-run our measurements and check our results.
- <kbd><b>O</b>pen</kbd>: all code is licensed under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).
  Every released version stays under that license, irrevocably.
- <kbd><b>A</b>I-assisted</kbd>: most of the code is written with Claude Code, and a
  human maintainer curates, reviews and tests every change. This lets us work
  from the full specifications, make project-wide changes consistently and keep
  test coverage high.
- <kbd><b>D</b>eterministic</kbd>: the same input and options always produce
  byte-identical output within a given version, with no hidden timestamps,
  random IDs or map-order surprises. Standards-driven work depends on this:
  archival formats such as PDF/A (ISO 19005), electronic signatures that hash a
  canonical form of the document (W3C XML-DSig, ETSI XAdES), and software
  validation in regulated quality systems (e.g. ISO 13485) all need the same
  input to give the same result, every time.
- <kbd><b>I</b>ndependent</kbd>: we build on our own work. A go*go library may
  depend on other go*go libraries, which follow the same six rules, so the
  family stays DRY without handing control to anyone else; each such dependency
  is a released, tagged version with its own tests, test log and provenance. We
  avoid third-party code wherever we can, and every exception (font shaping in
  GoPdfGo, for example) is a pure-Go module, pinned, listed and justified. The
  Go standard library is used where its result is fully determined by a
  specification and checked by our own tests. The libraries need no cgo, no
  browser and no JavaScript runtime.
  We write from the specifications and do not consult the source code of other
  implementations; we only run them as black boxes, to compare results. This
  keeps the origin of our code clear. It also has a price: we may miss a
  solution others have already found, so we measure ourselves against them and
  say where we are weaker.
  One library is an exception: GoPdfGo started from a fork of webrender and
  go-weasyprint, and its provenance file records the source and our changes.
- <kbd><b>E</b>fficient</kbd>: speed, memory use, binary size and output size are
  measured, compared with alternatives and tuned, never guessed.

## Projects

### Libraries

| Project | What it does |
|---|---|
| [GoMdGo](https://github.com/polestorm/gomdgo) | Markdown (CommonMark + GFM) to HTML, written from the specifications |
| [GoMermaidGo](https://github.com/polestorm/gomermaidgo) | Mermaid diagrams to SVG, PDF and PNG, without a browser |
| [GoHighlightGo](https://github.com/polestorm/gohighlightgo) | Syntax highlighting for source code, linear time even on hostile input |
| [GoPdfGo](https://github.com/polestorm/gopdfgo) | HTML + CSS + SVG to PDF with CSS Paged Media, PDF/A, PDF/UA and Factur-X |
| [GoXmlGo](https://github.com/polestorm/goxmlgo) | XML 1.0 with namespaces: streaming reader, streaming writer and a mutable tree on one token type, written from the W3C recommendations |
| [GoXsdGo](https://github.com/polestorm/goxsdgo) | XML Schema 1.0 (XSD) validation, streaming in bounded memory, with stable error codes |
| [GoMathGo](https://github.com/polestorm/gomathgo) | LaTeX math to MathML Core, safe by construction, with errors instead of silently dropped formulas |
| [GoBarcodeGo](https://github.com/polestorm/gobarcodego) | QR Code, Data Matrix, PDF417 and linear barcodes to SVG and PNG, with GS1 syntax checks |
| [GoDocxGo](https://github.com/polestorm/godocxgo) | Word documents (DOCX) to a document model and canonical Markdown, with a report of everything not carried over |
| [GoXPathGo](https://github.com/polestorm/goxpathgo) | XPath 1.0: data model, parser and evaluator, with the XSLT 1.0 patterns, written from the W3C recommendations |
| [GoXPath3Go](https://github.com/polestorm/goxpath3go) | XPath 3.1: parser and evaluator on the tree of GoXmlGo, written from the W3C recommendations and checked on the W3C test suite, with the error codes of the recommendation |
| [GoXsltGo](https://github.com/polestorm/goxsltgo) | XSLT 1.0 in pure Go, checked against xsltproc on the official Polish CRD stylesheets and on the W3C test suite |
| [GoZipGo](https://github.com/polestorm/gozipgo) | ZIP reader and writer for untrusted input, written from the format specification: an archive is accepted only when all of its structures agree, and the writer gives the same bytes every time |
| [GoRegexGo](https://github.com/polestorm/goregexgo) | Regular expressions of XPath 3.1 and XML Schema, written from the W3C recommendations: linear time without back-references, a step budget with them, no use of `regexp` |
| [GoSignGo](https://github.com/polestorm/gosigngo) | Electronic signatures of records (21 CFR Part 11, EU GMP Annex 11): sealed, chained and verifiable offline without the application |
| [GoAuthGo](https://github.com/polestorm/goauthgo) | Authentication for server-rendered web applications: Argon2id passwords, sessions, CSRF, throttling, TOTP, password reset and re-authentication, written from NIST SP 800-63B and the OWASP ASVS |
| [GoSqlDiffGo](https://github.com/polestorm/gosqldiffgo) | Schema comparison for SQLite, MySQL and PostgreSQL: a list of changes with a class each (safe, data, destructive), an `ALTER` script and an XML report, checked on the engines themselves |
| [GoDecimalGo](https://github.com/polestorm/godecimalgo) | Exact decimal numbers for amounts, quantities and rates: any length, a scale kept as written, rounding only where the caller asks, and no allocation for numbers that fit an `int64` |
| [GoSFormGo](https://github.com/polestorm/gosformgo) | User interfaces of Go programs designed like Delphi forms: controls and their order in an XML file of their own, without look or logic, drawn as HTML or text and bound to the program by name |
| [GoFontsGo](https://github.com/polestorm/gofontsgo) | Free OFL fonts embedded in Go programs, each with its licence, a source pinned to a commit and a tested list of the characters it covers, ready for `@font-face` and for PDF |

### Tools

| Project | What it does |
|---|---|
| [GoPeekGo](https://github.com/polestorm/gopeekgo) | Quick Look preview of Markdown on macOS, built on GoMdGo, GoMermaidGo and GoHighlightGo |

All go*go repositories share the [`gogo`](https://github.com/search?q=user%3Apolestorm+topic%3Agogo&type=repositories) topic.

## Measurements

Every comparison table in a go*go README links to its corpus, the measuring
tool, the methodology and the raw results the numbers are derived from.
Follow those links to reproduce any result.
