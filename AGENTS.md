# AGENTS.md

This file provides guidance to every AI coding agent, Claude Code included, when working with code in this repository. It is the only agent context file (Steelbore Standard §5.7); there is no `CLAUDE.md`.

## What this repository is

A data-only repository of domain blocklists for AdGuard / AdBlock-compatible
blockers. It has no application code, tests or CI. Each list is a pair of
hand-maintained **source** files compiled into a published **`.txt`** filter
by [`@adguard/hostlist-compiler`](https://github.com/AdguardTeam/HostlistCompiler).
Consumers subscribe to the `.txt` files on GitHub.

## Source → output mapping

Each `<Name>.json` is a hostlist-compiler config naming its source file and
format. Output is always `<Name>.txt`.

| List | Config | Source (edit this) | Source format |
|---|---|---|---|
| MJ Blacklist | `Blacklist.json` | `Blacklist.csv` | adblock: `\|\|domain^` |
| Malicious | `Malicious.json` | `Malicious.csv` | adblock, with `RemoveComments` transformation |
| StopPr0n | `StopPr0n.json` | `StopPr0n-NoFap.csv` | hosts: one bare domain per line |
| TempExceptions | `TempExceptions.json` | `TempExceptions.csv` | allowlist: `@@\|\|domain^$important`, or scoped with `$domain=` |

- **Never hand-edit the `.txt` files.** They are generated. Their header
  (Title, Description, Homepage, License) comes from the JSON config, and
  the compiler stamps a fresh `Last modified` timestamp every time it runs.
- `configuration.json` is an orphaned duplicate of `StopPr0n.json`. The build
  does not use it.
- `Malicious.csv` is a vendored snapshot from 2023 of third-party lists
  (DurableNapkin Scam Blocklist, URLHaus, Dandelion Sprout Anti-Malware,
  PhishTank/OpenPhish, Stalkerware Indicators, ShadowWhisperer, NoCoin, The
  Big List of Hacked Malware Web Sites). Each list keeps its own `! Title:`
  section header. Don't add entries to it by hand. Personal additions go in
  `Blacklist.csv`.
- Despite the `.csv` extension, the source files are plain line-oriented
  filter lists with no columns or delimiters.

## Day-to-day workflow: adding a domain

Almost every commit adds one or two domains to `Blacklist.csv`. Until the
planned Rust tool (Deflector) ships, the lists are maintained by hand:

1. Add the domain to `Blacklist.csv` as `||example.com^`: host only, with no
   scheme, path or port.
2. Keep the file sorted and free of duplicates:
   `LC_ALL=en_US.UTF-8 sort -u Blacklist.csv -o Blacklist.csv`. The order is
   the `en_US.UTF-8` locale order, which ignores punctuation. It is **not**
   byte order, so always set the locale as shown.
3. Regenerate only the list that changed:
   ```sh
   npx @adguard/hostlist-compiler@1.0.29 -c Blacklist.json -o Blacklist.txt
   ```
   Rebuilding a list stamps a new `Last modified` line in its `.txt` even
   when the source has not changed, so leave the other lists alone. The
   committed outputs were built with v1.0.29.
4. Add a line under today's date in `CHANGELOG.md`, then commit the source,
   its `.txt` and `CHANGELOG.md` together. Commit subjects look like
   `Added example.com`. Commits are GPG-signed.

## Checking a change

There is no test suite. Before committing, check the invariants of
`Blacklist.csv`:

```sh
LC_ALL=en_US.UTF-8 sort -c Blacklist.csv                  # must be sorted
LC_ALL=en_US.UTF-8 sort -f Blacklist.csv | uniq -di        # must print nothing (no case-only duplicates)
grep -Ev '^\|\|[a-z0-9._-]+\^$' Blacklist.csv             # must print nothing (lower-case ||host^)
```

## License

GPL-2.0-or-later (`LICENSE`). The JSON configs declare `GPLv2+`, and the
`.txt` headers repeat it.
