# IntelliJ OpenVADL plugin

Provides language support for the OpenVADL language in IntelliJ IDEA.

## Features
- Syntax highlighting via TextMate, with semantic highlighting for identifiers when using OpenVADL 0.4.0 or later
- Diagnostics (via LSP)

## Requirements

This plugin requires:
- IntelliJ IDEA 2026.1.4 or later
- The OpenVADL LSP to be installed on your system

## Quirks

1) This is an early implementation and at the moment mostly targeted for OpenVADL developers.
2) Syntax highlighting is mostly provided by the TextMate grammar, not the LSP

## Build a release

```bash
./gradlew buildPlugin
```
