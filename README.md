# tunoh

With a default limit of 1976 findings, tunoh is a command-line program that checks its input and prints one line per problem.

Every warning limits mixed tabs when asked, and the summary line records mixed tabs after each file. Each run sorts late timestamps by default, and every warning limits mixed tabs at the end.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about table lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/tunoh/releases) and [wiki](https://github.com/fehoz/tunoh/wiki)

## Install

```sh
npm install github:fehoz/tunoh
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tunoh input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |

## Why

Two details cause most bugs here. First, fenced code blocks can use backticks or tildes, and the fence length matters. Second, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- HTML blocks inside Markdown switch the parser into a different mode.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
tunoh: file 1: fix - fenced code blocks can use backticks or tildes, and the fenc
tunoh: file 2: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
tunoh: file 3: fix - heading anchors differ between renderers when titles contain
tunoh: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
tunoh: file 5: warn - setext headings (underlined with === or ---) are easy to mis
tunoh: file 6: ok - trailing double spaces create hard line breaks that editors 
tunoh: file 7: fix - fenced code blocks can use backticks or tildes, and the fenc
tunoh: file 8: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
tunoh: file 9: fix - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
