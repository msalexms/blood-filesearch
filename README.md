<p align="center"><img src=".github/header.svg" alt="blood-filesearch: Search and filter files too big to load" width="100%"></p>

# blood-filesearch

[![CI](https://github.com/msalexms/blood-filesearch/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-filesearch/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-filesearch?color=d3202f)](https://github.com/msalexms/blood-filesearch/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-filesearch.svg)](https://bloodpkg.org/pkg/msalexms/blood-filesearch/)

**Text search and line filtering for files too big to load, in Blood.**

It works on a file in pieces of 4 MB, so a log of any size can be searched without holding it in memory. You supply the bytes, so the file can be on a disk, on a server or in memory.

## Features

- Next or previous match from any offset, wrapping around the file
- Matches that cross two pieces are found
- Filtering to the lines that contain any of several texts, with line number and offset
- Optional case-insensitive matching (ASCII)
- Bounded results: you set how many lines to keep
- No dependencies and no I/O of its own

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "filesearch", source: .Git { url: "https://github.com/msalexms/blood-filesearch", tag: "v0.1.3" } }
]
```

Then run `blood pkg lock`. Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.1.2`](https://github.com/msalexms/blood-filesearch/tree/v0.1.2). Blood is pre-alpha, so expect this library to change with it.

## Quick start

```blood
// The next "timeout" from `from` on, wrapping around the file.
let hit = filesearch.find(size, from, "timeout", true, true) { at, len => read_piece(at, len) }

// Every line with either word.
let f = filesearch.Filter.new("ERROR | WARN", true, 10000)
f.push(piece)       // the file in order, in pieces of any size
f.finish()
for hit in f.hits { print("${hit.line}: ${hit.text}") }
```

## Guide

### Finding

`find(total, from, query, ignore_case, forward, read)` returns the offset of the next match starting at or after `from`, or of the previous one starting before it when `forward` is false. `read(offset, length)` returns up to `length` bytes, fewer only at the end of the file. The reader may do I/O.

### Filtering

` | ` separates alternatives in the query. Give `push` the file in order and call `finish` at the end. Each `Hit` has the line number (from 1), the offset where the line starts and its text. `capped` is set when there were more matching lines than the limit.

## API

| API | What it does |
| --- | --- |
| `find` | Offset of the next or previous match |
| `Filter.new`, `push`, `finish` | Collects the matching lines in `hits` |
| `Hit` | `line`, `at` and `text` of one matching line |
| `plan` | The overlapping `(offset, length)` pieces that `find` reads |
| `CHUNK`, `MAX_LINE`, `MAX_KEPT` | 4 MB read at once, 1 MB longest line, 4 KB kept of each |

## Platforms

Windows and Linux. The library is pure Blood; any capability needed to read the file belongs to your reader.

## Limits

- Plain text only, no regular expressions. Ignoring case folds ASCII letters only.
- `Filter` keeps at most the number of lines you give it, and 4 KB of each.
- A line over 1 MB may be treated as several, and a match across such a cut is missed.

## Development

```sh
blood test
```

## Related

- [blood-logtime](https://github.com/msalexms/blood-logtime): jump to a time in the same large logs
- [blood-edit](https://github.com/msalexms/blood-edit): a terminal text editor that uses this library

## Licence

MIT, see [LICENSE](LICENSE).
