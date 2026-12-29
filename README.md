# domuw

This repository holds domuw, a dependency-free TypeScript helper that makes big fix on JSON documents predictable.

domuw: compact json utility for big fix (typescript)


## Links

- [Releases](https://github.com/fehoz/domuw/releases) and [wiki](https://github.com/fehoz/domuw/wiki)

## Usage

```sh
npx domuw input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, integers above 2^53 lose precision when parsed as IEEE-754 doubles. Second, NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/domuw
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
domuw: document 1: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
domuw: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
domuw: document 3: warn - duplicate object keys are legal per RFC 8259 but most parser
domuw: document 4: warn - a UTF-8 byte order mark before the first brace breaks many s
domuw: document 5: fix - deeply nested arrays can exhaust a recursive parser's stack
domuw: document 6: ok - key order is not significant, so canonical output needs an e
domuw: document 7: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
