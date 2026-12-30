<div align="center">

<img src="docs/banner.svg" alt="capillary — Guide cards served over HTTP on port 8100." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-fb7185?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-fb7185?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-fb7185?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-fb7185?style=flat-square)](https://novaterraventures.digital/capillary/)

**Guide cards served over HTTP on port 8100.**

Site: https://novaterraventures.digital/capillary/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

An `http.App` layer whose routes are the guide topics: `/` and `/guide/{topic}`.

![capillary running in a terminal](docs/screenshot.png)

## What it does

- `card()` returns a short rule for `ownership`, `effects` and `testing`, or `unknown topic`.
- The `Guide` layer registers `/` and `/guide/{topic}`; `http.serve(8100)` starts it.
- A loopback test checks that `/guide/ownership` returns 200 with the ownership rule.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_guideserver &
$ curl -s localhost:8100/guide/ownership
One writer or many readers, no lifetime syntax.
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0`

## Originality

First Blood HTTP server whose routes are the guide topics themselves.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/capillary/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
