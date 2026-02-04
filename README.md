[![Compile and run tests](https://github.com/alessandrocandolini/faraday/actions/workflows/ci.yml/badge.svg)](https://github.com/alessandrocandolini/faraday/actions/workflows/ci.yml) [![codecov](https://codecov.io/gh/alessandrocandolini/faraday/graph/badge.svg?token=ETZTKvsBIk)](https://codecov.io/gh/alessandrocandolini/faraday)

# Faraday

Faraday is a drop-in replacement for the [Codex CLI](https://developers.openai.com/codex/cli/) that runs the agent inside Docker containers to enforce an external isolation perimeter and provide stronger safety guarantees.

Isolation is enforced outside the agent process, at the container / VM boundary, by executing Codex within a fixed perimeter (filesystem, network, environment), removing ambient access and requiring explicit, auditable capabilities.

Dockerisation is not a perfect security boundary and container escapes are possible. Nevertheless, it enforces isolation outside the agent process and materially narrows the attack surface relative to in-process controls, while attempting to preserve the ergonomics of the original tool.

## How to build and run locally

The project uses the [Haskell tool stack](https://docs.haskellstack.org/en/stable/README/). The recommended way to install stack is by using [ghcup](https://www.haskell.org/ghcup/).
It's also possible to use [the nix package manager](https://nixos.org/), but this project does not provide a nix configuration file.

Assuming `stack` is installed in the system, to **build** the project use
```
stack build
```
To **build and run the tests**, run
```
stack test
```
or equivalently
```
stack build --test
```
For **faster feedback loop** during development, it's possible to run tests continuously on every file change:
```
stack test --fast --file-watch
```
To run tests with **test coverage** instrumentation,
```
stack test --coverage
```
which generates a textual and HTML report.

Note: Tests are run in the CI and test coverage reports are automatically uploaded to codecov.

To **run** the executable via slack,
```
stack exec faraday
```
or passing arguments
```
stack exec faraday -- -v doctor
```

To **install** the executable under `~/.local/bin`,
```
stack install
```
and the executable can be run with `faraday` assuming `~/.local/bin` is in the `$PATH` variable.

To run a version of **ghci** compatible with the resolver
```
stack ghci
```
For more information about how to use `stack`, refer to the [official docs](https://docs.haskellstack.org/en/stable/).

This projects uses [optparse-applicative](https://hackage.haskell.org/package/optparse-applicative) to implement command-line arguments parsing. Optparse-applicative automatically generates an helper from code. It's recommended to use the generated helper to explore all the available CLI options.
