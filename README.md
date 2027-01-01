# KTP Community Documentation

[![Discord](https://img.shields.io/badge/Discord-KTP%20League-5865F2?logo=discord&logoColor=white)](#)
[![Game](https://img.shields.io/badge/Game-Day%20of%20Defeat%201.3-green)](#)

Welcome to the official documentation repository for the **KTP Competitive League** for Day of Defeat 1.3.

---

## Documentation

| Document | Description |
|----------|-------------|
| [KTP Ruleset](KTP%20Ruleset.md) | Official league rules and regulations |
| [KTP Cvar List](KTP%20Cvar%20List.md) | Required and recommended client CVAR settings |
| [KTP Ruleset — Español](KTP%20Ruleset.es.md) | Spanish translation (courtesy; English governs) |
| [KTP Ruleset — Português](KTP%20Ruleset.pt.md) | Portuguese translation (courtesy; English governs) |

---

## Translations

**The English ruleset is the official and controlling version** (Rule 1.15). The Spanish and
Portuguese files are provided as a courtesy; where they differ from the English, the English governs.

Each translation opens with a `ktp-translation` comment recording the SHA-256 of the English ruleset
it was made from. ktpleague.gg re-checks that on every render and warns readers when it no longer
matches, so a translation that falls behind says so rather than quietly stating a superseded rule.

**When you change `KTP Ruleset.md`:** update both translations and refresh the `source-sha256` in
each (see below). A workflow opens a tracking issue when a push to `main` changes the English ruleset
and a translation does not carry the new value, so the debt is recorded even when nobody remembers. Rule numbers (`2.7`, `§1.13`, `3.9.a`) are
deliberately **not** translated — they are the citation anchors, and must stay identical in every
language.

**Computing `source-sha256`:** the site ignores line endings and trailing blank space, so a plain
`sha256sum` of the file gives the wrong value and readers are told a current translation is out of
date. Once the English change is on `main`, run `git fetch`, then:

```bash
git show 'origin/main:KTP Ruleset.md' | perl -0777 -pe 's/^\xEF\xBB\xBF//; s/\r\n/\n/g; s/\s+\z//' | sha256sum
```

The Cvar List translations use the same method, with `KTP Cvar List.md` in the command.

---

## Quick Links

- **Discord:** Join the KTP Discord for scheduling, announcements, and support
- **Disputes:** File disputes with a short written reason until the end of the regular season (Rule 3.7, Rule 5.6)
- **Server Configs:** Contact KTP Admins (Jrod/Nein) for server configuration

---

## Questions?

Contact KTP Admins via Discord for any questions about rules, eligibility, or technical issues.
