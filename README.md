# zuroj

Use zuroj when you want gps strip on image metadata to fail loudly in CI instead of quietly in production.

Gps strip checks for image metadata (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: EXIF date-times have no time zone unless the offset tags are present. Example two: metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/gomyx/zuroj
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zuroj sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--json` | emit a JSON array of findings |

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[OK] zuroj tag=1 EXIF date-times have no time zone unless the offset tags are
[WARN] zuroj tag=2 metadata can leak location and device details when images ar
[FIXABLE] zuroj tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] zuroj tag=4 resizing tools often drop metadata silently
[OK] zuroj tag=5 XMP and IPTC can hold conflicting values for the same field
[OK] zuroj tag=6 EXIF orientation means stored pixels may be rotated relative
[OK] zuroj tag=7 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- No release yet.
