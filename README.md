# blood-filesearch

Finding text and filtering lines in files too big to load, for
[Blood](https://github.com/anomalyco/blood). The file is read in pieces of 4 MB.

```
Dep { name: "filesearch", source: .Git { url: "https://github.com/OWNER/blood-filesearch", tag: "v0.1.0" } }
```

```
// The next "timeout" after `from`, wrapping around the file.
let hit = filesearch.find(size, from, "timeout", true, true) { at, len => read_piece(at, len) }

// Every line with either word.
let f = filesearch.Filter.new("ERROR | WARN", true, 10000)
f.push(piece)       // the file in order, in pieces of any size
f.finish()
for hit in f.hits { print("${hit.line}: ${hit.text}") }
```

- You read the file, so it can be on a disk, on a server or in memory. The reader may do IO.
- Plain text only, no regular expressions. Ignoring case folds ASCII letters only.
- A match across two pieces is found.
- `Filter` keeps at most the number of lines you give it, and 4 KB of each. A line over 1 MB is
  treated as several, and a match across that cut is missed.
- No dependencies.

`blood test` runs the tests. MIT license.
