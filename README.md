<p align="center"><img src=".github/header.svg" alt="blood-logtime: Jump to a moment in a huge log without loading it" width="100%"></p>

# blood-logtime

[![CI](https://github.com/msalexms/blood-logtime/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-logtime/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-logtime?color=d3202f)](https://github.com/msalexms/blood-logtime/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-logtime.svg)](https://bloodpkg.org/pkg/msalexms/blood-logtime/)

**Seeking by time in huge log files, for Blood.**

It reads the timestamps of a few lines and binary searches the file offsets, so it finds a moment without loading or indexing the log. You supply the bytes through a function, wherever the file is.

## Features

- Offset of the first line stamped at or after a time
- Parses `dd/mm/yyyy`, `dd-mm-yyyy`, `yyyy-mm-dd` and `yyyy/mm/dd` timestamps
- Lines without a timestamp, such as stack traces, are skipped over
- Reads what a person types: a date and time, or only a time of day
- No dependencies and no I/O of its own

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "logtime", source: .Git { url: "https://github.com/msalexms/blood-logtime", tag: "v0.1.0" } }
]
```

Then run `blood pkg lock`. Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.1.1`](https://github.com/msalexms/blood-logtime/tree/v0.1.1). Blood is pre-alpha, so expect this library to change with it.

## Quick start

```blood
let when = logtime.parse_target("17/12/2026 06:55", .None)
if when is .Some(t) {
    // `read(offset, length)` returns up to `length` bytes of your file.
    let offset = logtime.seek(size, t) { at, len => read_chunk(at, len) }
}
```

## Guide

A line timestamp is a date in one of the formats above, a space or `T`, and `hh:mm:ss`. It may be inside `[...]` or after a short prefix: it has to start within the first 30 bytes of the line.

`parse_target` takes `date hh:mm` or `date hh:mm:ss`, with `/` or `-` in the date. With only a time, it uses the day given as `ref_day`; `first_time` reads that day from the start of a log.

`seek` returns the start of the first line stamped at or after the target. When it finds none, it returns `total - 1` (0 for an empty file).

## API

| API | What it does |
| --- | --- |
| `DateTime`, `DateTime.new` | A date and time; `.None` for one that does not exist |
| `parse_line` | The timestamp of a line |
| `parse_target` | What a person types in "go to" |
| `first_time` | The first timestamp in the first 2000 lines of a block |
| `seek` | Offset of the first line at or after a time |

## Platforms

Windows and Linux. The library is pure Blood; any capability needed to read the file belongs to your reader.

## Limits

- Lines must be in time order.
- Time zones and fractions of a second are ignored.
- A long stretch without a timestamp is read whole, piece by piece.

## Development

```sh
blood test
```

## Related

- [blood-filesearch](https://github.com/msalexms/blood-filesearch): search and filter the same large logs
- [blood-edit](https://github.com/msalexms/blood-edit): a terminal text editor that uses this library

## Licence

MIT, see [LICENSE](LICENSE).
