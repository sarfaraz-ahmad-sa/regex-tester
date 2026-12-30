# Regex Tester

**Test regular expressions live with matches, positions and capture groups.**

[![Live](https://img.shields.io/badge/Live-regex-tester-0F766E?style=for-the-badge)](https://sarfaraz-ahmad-sa.github.io/regex-tester/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

A fast way to debug patterns for forms, validators, log parsing or search-and-replace. Supports global, case-insensitive, multiline and dotAll flags.

## Features

- Live match highlighting as you type
- Shows match index and capture groups
- Flags: g, i, m, s
- Clear error messages for invalid patterns
- Never sends your text anywhere

## Live demo

**https://sarfaraz-ahmad-sa.github.io/regex-tester/**

## How to use

Enter the pattern **without slashes** (for example `\\b\\w+@\\w+\\.\\w+`), choose flags and paste the test text. Matches appear instantly with their positions.

## Privacy

- Runs entirely in your browser — nothing is uploaded to any server.
- No signup, no tracking scripts, no cookies.
- Works offline after the first load.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No build step, no dependencies.

## Run locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Related tools

- [SEEF Tools hub — 123 free browser tools](https://sarfaraz-ahmad-sa.github.io/seef-tools/)
- [OpenReportOps](https://github.com/sarfaraz-ahmad-sa/OpenReportOps) — reporting analysis toolkit with an MCP server
- [sql-server-health-kit](https://github.com/sarfaraz-ahmad-sa/sql-server-health-kit) · [mysql-health-kit](https://github.com/sarfaraz-ahmad-sa/mysql-health-kit)
- [env-doctor](https://github.com/sarfaraz-ahmad-sa/env-doctor) · [laravel-production-checklist](https://github.com/sarfaraz-ahmad-sa/laravel-production-checklist)

## License

[MIT](LICENSE) © Sarfaraz Ahmad
