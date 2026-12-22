# bazux

bazux is a converter for dates and instants, accepting nearly any notation and showing the equivalents along with the assumption it made.

## What it solves

One system writes epoch integers, another stores millionths of a second, TLS tools speak GMT and people speak in local shorthand. Reconciling them during an incident invites errors of three orders of magnitude or of an offset.

## Usage

```sh
bazux 1609459200
bazux --zone Africa/Cairo 1609459200987654
bazux --from Europe/Dublin '2023-03-26 01:45'
```

For plain integers the digit count decides among the four resolutions, and the output says which was assumed. Force a choice with `--unit`.

## Output

You receive the Zulu form, your own wall clock, the Unix value, the weekday, the week number and a human distance from now. Scripts can request one bare field via `--only`.

## Gaps and overlaps

Wall clock readings skip and repeat. A reading inside the missing spring hour is rejected with its two neighbours displayed. An autumn repeat yields two answers, listed together. Choosing quietly is the source of many off-by-an-hour invoices and calendar slips.

## Unusual epochs

Excel day counts, NTFS ticks, Cocoa reference dates and GPS seconds are supported when named explicitly, because their digits alone cannot identify them. GPS time does not include leap seconds, and the conversion applies the current offset from a small bundled table.

## Zone data

Zones come from the system's tz database, and the version in use is printed with `--info`. Governments change offsets with little notice, so an old container image can convert future dates wrongly without any error.

## Arithmetic

`bazux diff` takes two inputs in any of the accepted forms and prints the elapsed time, counting real seconds across transitions. `bazux add 90d` moves an instant forward by exact days, and `--calendar` keeps the wall time instead.

## Return codes

The exit status is 0 on success, 1 for a nonexistent local time and 2 for input that no parser accepted.

## Piping logs

`--annotate` reads lines from standard input and appends a readable time after each epoch number it finds, leaving the rest of the line untouched. Only values that land between 2000 and 2100 are treated as times.

## Leap seconds

Unix time pretends that every day has 86400 seconds. A reading of 23:59:60 is therefore accepted on input, noted as a leap second and mapped to the following midnight, which is what most servers do. If your system smears the adjustment across a day, expect differences of up to half a second when comparing logs from another provider.

## Ambiguous input

A date such as 03/04/2025 means March to one reader and April to another. bazux refuses it unless you say `--dayfirst` or `--monthfirst`, and prints both candidates in the error so that you can choose. Two digit years are rejected outright.

## Installation

It is a single file using the standard zone support of Python 3.9 or later, with no network access at any point.
