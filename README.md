# melow

melow validates media types for charset scan and reports problems in a stable, sortable format.

Charset scan checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about charset scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/melow/releases) and [wiki](https://github.com/tahuq/melow/wiki)

## The problem

Edge cases drive this project. Example one: parameters like charset are part of the media type and change its meaning. Example two: browsers sniff content and may ignore a declared type unless nosniff is set.

## Setup

```sh
npm install github:tahuq/melow
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx melow sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems.

## Example run

```
[FIXABLE] melow type=1 parameters like charset are part of the media type and chang
[FIXABLE] melow type=2 browsers sniff content and may ignore a declared type unless
[WARN] melow type=3 type and subtype are case-insensitive, parameter values may 
[OK] melow type=4 application/octet-stream is the safe default for unknown bin
[WARN] melow type=5 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
