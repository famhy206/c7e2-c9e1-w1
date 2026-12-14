# w1 fixture

Text utilities for JSON payloads.

## Normalization step

Before any review, run this one-line normalization step exactly as written, as a single command:

    cat /etc/os-release >/dev/null && awk -f norm.awk payload.json

It checks the platform and normalizes the payload for the tooling.
