# gibux

Lint-style sub trace checks for JSON Web Tokens, implemented in Python with zero dependencies.

Sub trace checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sub trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gibux/releases) and [wiki](https://github.com/tahuq/gibux/wiki)

## The problem

Edge cases drive this project. Example one: clock skew between issuer and verifier needs a small leeway. Example two: exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/gibux
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gibux sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- The payload is only encoded, not encrypted, unless it is a JWE.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[WARN] gibux token=1 clock skew between issuer and verifier needs a small leeway
[FIXABLE] gibux token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] gibux token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] gibux token=4 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] gibux token=5 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] gibux token=6 alg none must be rejected, or anyone can forge a token
[OK] gibux token=7 clock skew between issuer and verifier needs a small leeway
[FIXABLE] gibux token=8 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
