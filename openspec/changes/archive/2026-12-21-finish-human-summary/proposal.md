## Why

In [#411](https://github.com/corwinm/arashi-arashi/issues/411), a six-repository dry run took 65 lines and showed no recorded confirmations even when discard approval was required.

## What Changes

Make the default human report concise and add `-v, --verbose` for full evidence. This refines the human presentation of the coordinated workspace finish requirements. Exact evidence and ordered previews remain mandatory in verbose and JSON reports.

## Impact

Update the CLI, completions, documentation and agent reference. Keep selection, consent, revalidation, cleanup, redaction, exit codes and JSON unchanged.
