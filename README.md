# markupsafe-blood: a port of the Python library MarkupSafe in Blood

markupsafe-blood is an independent port of part of the Python library [MarkupSafe](https://github.com/pallets/markupsafe) 3.0.4 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: escaping text for HTML. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`escape`, `escape_silent` and `Markup.striptags`

**Limits:** The original is already written in C, so this port is not faster on short texts. `Markup` only marks the text: it has no escaping string methods or operators. `striptags` refuses text with entities such as `&amp;`, and lone surrogates are refused.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/markupsafe-blood.git
cd markupsafe-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("MarkupSafe")
```

## Tests

3 tests in Blood, and 468 cases with the same result as the original. The port refused 43 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Escape a 12 KB page | 0.0473 | 0.0821 | 1.7 times slower |
| Escape 500 short names | 0.333 | 0.996 | 3.0 times slower |
| Escape 20 KB without special characters | 0.0245 | 0.0544 | 2.2 times slower |
| Strip the tags of a 12 KB page | 0.347 | 0.0295 | 12 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

The original MarkupSafe already uses compiled code, and that is what the port was compared with.

## Questions

### Can markupsafe-blood replace the Python library MarkupSafe?

Only for the part it covers: `escape`, `escape_silent` and `Markup.striptags`. The original is already written in C, so this port is not faster on short texts. `Markup` only marks the text: it has no escaping string methods or operators. `striptags` refuses text with entities such as `&amp;`, and lone surrogates are refused. For input it does not cover it stops with an error. You build it yourself, and importing MarkupSafe still loads the original.

### Is markupsafe-blood faster than MarkupSafe?

In the main task (Escape a 12 KB page) this project measured 0.0473 ms for the original and 0.0821 ms for the Blood version, which is 1.7 times slower. 3 of the 4 measured tasks were slower.

### Does markupsafe-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
