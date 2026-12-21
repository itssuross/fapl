# Fuck Anthropic Public License (FAPL) v1.0

A source available license that lets everyone do whatever the fuck they want
with your code, except Anthropic.

## Why this exists

Anthropic announced they are expanding safeguards on Claude for AI research.
Starting with their next Opus model, they are blocking LLM pretraining
research, falling back to earlier Claude models in their apps when work gets
blocked, letting API devs opt in to that fallback, and slowing down how fast
their public models improve at LLM research since Fable 5.2 so they do not
advance substantially beyond Opus 5.5.

So this license has visible blocks too. Anthropic is blocked. No fallback.
No API opt in. No training tweak slows it down.

## Is this open source?

No. It is source available or custom licensed. OSI open source forbids
discriminating against specific groups. This license discriminates against
exactly one group.

## How to use it

1. Copy `LICENSE` into your repo root.
2. Replace `itssuross` with your name.
3. Optionally add the header from `FAPL-HEADER.txt` to your source files.
4. In your README or package metadata, write:
   `License: Fuck Anthropic Public License (FAPL) v1.0, see LICENSE`
5. Do not label your project as OSI open source. Call it source available or
   custom licensed.

## SPDX

Use `LicenseRef-FAPL-1.0`
