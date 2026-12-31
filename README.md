<p align="center">
  <a href="https://kobol-lang.org/">
    <img src="https://raw.githubusercontent.com/kobol-lang/kobol/main/assets/logo.svg" alt="Kobol" width="96">
  </a>
</p>

<h1 align="center">Kobol Homebrew Tap</h1>

Official Homebrew formulas for the Kobol programming language and Kobol Compact.

## Install

```bash
brew tap kobol-lang/tap
brew install kobol
```

Install the target that matches the application's Java floor:

```bash
brew install kobol       # Kobol Java 21
brew install kobol-8     # Kobol Compact Java 8 bytecode
brew install kobol-17    # Kobol Compact Java 17 bytecode
```

All three formulas currently serve release `0.1.7`.

The native `kobol` command uses the Java 21 runtime to run compiled programs.
The Compact formulas emit Java 8 or Java 17 bytecode.

## Verify

```bash
kobol --version
kobol-8 --version
kobol-17 --version
```

## Official resources

- [Kobol website](https://kobol-lang.org/)
- [Kobol Java 21](https://github.com/kobol-lang/kobol)
- [Kobol Compact](https://github.com/kobol-lang/kobol-compact)
- [Language specification](https://github.com/kobol-lang/kobol/blob/main/docs/LANGUAGE_SPEC.md)
- [Documentation and tutorials](https://github.com/kobol-lang/kobol-tutorial)

## Formula ownership

The [`kobol` release workflow](https://github.com/kobol-lang/kobol/blob/main/.github/workflows/release.yml)
generates and publishes the core formula.
The [`kobol-compact` release workflow](https://github.com/kobol-lang/kobol-compact/blob/main/.github/workflows/release.yml)
generates and publishes the two Compact formulas.

This tap is an installation endpoint, not a source mirror.
