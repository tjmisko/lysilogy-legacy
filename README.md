# Lysilogy

Lysilogy makes research literatures more navigable. Given a collection of PDFs and ePUBs, it builds citation graphs, reading lists, summaries, glossaries, and extracts key artifacts.

## Requirements

- Rust 1.88 or newer
- Node.js 22 or newer
- Poppler's `pdftotext` and `pdfinfo`
- Optionally, an authenticated `codex` or `claude` CLI for model-backed analysis

## Quick start
```sh
cd web
npm install
npm run build
cd ..
cargo run -- serve
```

Open `http://127.0.0.1:7319`.


```sh
cd web && npm run build && cd ..
cargo build --release
./target/release/lysilogy serve
```

## Configuration

| Flag | Environment variable | Default |
| --- | --- | --- |
| `--library` | `LYSILOGY_LIBRARY` | `local-articles` |
| `--data` | `LYSILOGY_DATA` | `.lysilogy` |
| `--notes` | `LYSILOGY_NOTES` | `Notes` |
| `--config` | `LYSILOGY_CONFIG` | Optional `lysilogy.config.json` |
| `--bind` (serve) | — | `127.0.0.1:7319` |
| `--web` (serve) | — | `web/dist` |

```sh
cargo run -- --library /path/to/Articles --data /path/to/lysilogy-data serve
```
