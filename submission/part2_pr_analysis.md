# Part 2 — Pull Request Analysis

> **Integrity Declaration.** I declare that all written content in this
> assessment is my own work, created without the use of AI language models
> or automated writing tools. All technical analysis and documentation
> reflects my personal understanding and has been written in my own words.

I chose the `beetbox/beets` repository for this section. It has a clean
plugin architecture and a manageable codebase (~96 % Python, ~2.6 M bytes),
which makes individual PRs tractable to read end-to-end. After scanning
all ten PRs listed for the repository, I settled on the following two
because I felt confident I could trace every code change to the user-visible
behaviour it produces:

1. **PR #3877 — *Web readonly*** ([link](https://github.com/beetbox/beets/pull/3877))
2. **PR #4199 — *Configurable duplicate keys*** ([link](https://github.com/beetbox/beets/pull/4199))

---

## PR #3877 — Web readonly

- **Author:** @GrahamCobb
- **Status:** Merged Mar 12, 2021 by @sampsyo
- **Size:** 8 commits, 4 files changed (web plugin source, web plugin
  tests, documentation, changelog)
- **Fixes:** [#3870](https://github.com/beetbox/beets/issues/3870)

### PR Summary

The beets `web` plugin exposes a REST API (built on Flask) that lets
external clients query, modify and delete items in the user's music
library over HTTP. Before this PR, every endpoint — `GET`, `PATCH` and
`DELETE` — was wide open once the server started. Issue #3870 pointed
out that this is a security concern: anyone on the local network could
destroy data through a stray `DELETE` call.

This PR introduces a new `readonly` configuration option under the
`web:` section of `config.yaml`. When `readonly` is `true` (which is
now the **default**), the server returns `405 Method Not Allowed` for
any `DELETE` or `PATCH` request. Setting `readonly: no` restores the
previous read-write behaviour. The change is intentionally backwards-
incompatible in the safe direction: existing deployments that relied on
write operations need to add one config line, but every other user gets
a safer default for free.

### Technical Changes

- **`beetsplug/web.py`** — The Flask app now checks
  `app.config['READONLY']` at the top of every `PATCH` and `DELETE`
  handler. If the flag is truthy, it returns a `405` response early.
  The plugin's `__init__` reads `self.config['readonly'].get(bool)` from
  beets' config system and propagates it into Flask via
  `app.config['READONLY']`.

- **`test/test_web.py`** — New test methods exercise the matrix of
  (readonly=true, readonly=false) × (DELETE item, DELETE album, PATCH
  item, PATCH album). Each test verifies both the HTTP status code and
  the state of the database after the call (e.g. deleting with readonly
  off actually removes the row; deleting with readonly on leaves it
  intact).

- **`docs/plugins/web.rst`** — Documents the new `readonly` option,
  including its default value and the fact that this is a breaking change
  for users who previously relied on write endpoints.

- **`docs/changelog.rst`** — Changelog entry under the relevant release
  section, crediting @GrahamCobb and linking to issue #3870.

### Implementation Approach

The approach is deliberately minimal. Rather than reorganising the Flask
route structure or introducing middleware, the PR adds a simple boolean
guard at the top of each write handler:

```python
if app.config['READONLY']:
    return flask.abort(405)
```

This keeps the diff small and avoids touching the read paths at all. The
config plumbing follows the standard beets pattern: the plugin class
declares a default via `self.config.add({'readonly': True})`, and the
Flask app reads it during startup. An interesting bug surfaced during
review: in the initial implementation the author forgot to actually copy
the value from beets config into Flask's `app.config`, so the flag was
always stuck at its default. @sampsyo caught this during code review,
and the fix (commit `4ffe9a2`) also simplified how tests set the
`readonly` flag, eliminating a test-ordering issue discovered when
running with `--random-order`.

### Potential Impact

The most notable impact is the **intentional breaking change**: existing
users who send `PATCH` or `DELETE` requests to the web plugin will
suddenly get 405 responses after upgrading. The maintainers discussed
this in issue #3870 and decided the security improvement outweighed the
inconvenience, since the fix is a single config line. Beyond that, the
change is isolated to the web plugin — it touches no core beets code, no
database schema, no importer logic, and no other plugins.

---

## PR #4199 — Configurable duplicate keys

- **Author:** @jcassette (with follow-up commits by @sampsyo)
- **Status:** Merged Aug 21, 2022 by @sampsyo
- **Size:** 11 commits across multiple iterations, touching
  `beets/importer.py`, `beets/dbcore/db.py`, `beets/library.py`,
  `docs/reference/config.rst`, `docs/changelog.rst`, and test files.

### PR Summary

When beets imports new music, it checks whether the library already
contains a duplicate — historically, an album was considered a duplicate
if `albumartist` and `album` matched. This was too rigid: if you collect
vinyl rips alongside CD rips of the same album, the importer would flag
them as duplicates even though they are different *releases* you want to
keep.

This PR adds a new config option `duplicate_keys` that lets the user
specify which fields the importer should compare when deciding whether
something is a duplicate. Two sub-keys are supported:

```yaml
import:
    duplicate_keys:
        album: albumartist album format
        item: artist title
```

The `album` key controls album-level duplicate detection; the `item` key
(originally called `single`, renamed by @sampsyo for consistency)
controls singleton/item-level detection. Adding `format` to the album
list, for example, means that a FLAC rip and a vinyl rip of the same
album will no longer collide.

### Technical Changes

- **`beets/importer.py`** — The `ImportTask.find_duplicates` and
  `SingletonImportTask.find_duplicates` methods now read
  `config['import']['duplicate_keys']` and pass the list of field names
  to a new query-construction utility rather than hard-coding
  `albumartist` + `album`.

- **`beets/dbcore/db.py`** — A new `Model.attribute_query` class method
  (added by @sampsyo during review clean-up) constructs a
  `dbcore.AndQuery` from a dict of `{field: value}` pairs. This is a
  general-purpose utility that the importer now uses but that could serve
  any part of the codebase.

- **`beets/library.py`** — Temporary `Album` and `Item` instances are
  created from `chosen_info` so that computed (inline) fields are
  available for the query. This was a deliberate design decision
  discussed at length in the PR comments: inline fields like
  `%upper{artist}` are not in the raw metadata dict, so the only way to
  get their values is to construct a model object and let the computed-
  field machinery run.

- **`test/test_importer.py`** — New test cases cover the happy paths
  (duplicate detected when keys match, not detected when an extra key
  differs) for both albums and singletons. Edge cases like `None`-valued
  fields (e.g. a release with no `year` on MusicBrainz) are discussed in
  the PR thread, though not all are covered by tests.

- **`docs/reference/config.rst`** and **`docs/changelog.rst`** —
  Document the new option with examples.

### Implementation Approach

The core idea is a generalisation of the existing `chosen_ident` helper.
Previously, `chosen_ident` returned a hard-coded `(albumartist, album)`
tuple and passed it to a hard-coded `MatchQuery`. The PR replaces this
with a configurable list of field names: for each name in
`duplicate_keys`, it looks up the value from the import candidate (or
from a temporary model object for computed fields), then builds an
`AndQuery` of `MatchQuery` objects — one per field. The result is passed
to `lib.albums(query)` or `lib.items(query)`.

The PR went through several review iterations. Key evolution points:

1. **Why create temporary model instances?** @sampsyo asked this twice.
   The answer is that inline/computed fields (defined via the `inline`
   plugin) are not present in the raw `chosen_info` dict — they only
   materialise when you instantiate an actual `Album` or `Item` object.
   Without the temporary object, users who added an inline field to
   `duplicate_keys` would get silent `None` values and broken matching.

2. **Moving query utilities to `dbcore`.** @sampsyo suggested that the
   `construct_match_queries` helper was general enough to live in
   `dbcore.Model` rather than be duplicated in both `Album` and `Item`.
   He refactored this himself in the last batch of commits.

3. **Renaming `single` → `item`.** The initial config used `single` as
   the sub-key name, but beets' docs and UI consistently say "item" for
   non-album tracks, so @sampsyo renamed it for consistency.

### Potential Impact

This PR modifies the **importer pipeline**, which is one of the most
critical paths in beets. The risk is mitigated by the fact that the new
behaviour is additive — the default `duplicate_keys` replicate the old
hard-coded fields, so existing configs behave identically unless the user
opts in.

One subtle edge case surfaced in the PR discussion: if a `duplicate_keys`
field has a `None` value (e.g. `year` on a release that MusicBrainz
does not have a date for), the `MatchQuery` for that field will not match
any row, and the importer will silently import duplicates without
warning. A community user (@allesmi) reported exactly this scenario.
This is a known limitation rather than a bug — the same behaviour existed
with the old hard-coded logic for `albumartist` and `album`, but it
becomes more visible now that users are encouraged to add fields like
`year`.

---

## Why these two?

I picked these PRs because they sit at very different layers of beets
yet are each self-contained enough to understand without reading the
entire codebase.

**PR #3877** is a textbook access-control addition to a web-facing
plugin — a Flask guard clause, a config flag, and thorough tests. It
shows how beets' config system bridges into Flask, and how to handle a
backwards-incompatible default change responsibly.

**PR #4199** digs into the **importer pipeline** and the `dbcore` query
construction layer — the beating heart of beets. It is substantially
more complex (11 commits, multiple review rounds, edge cases around
computed fields and `None` values), but the discussion thread is one of
the clearest I have read in the project. Studying how @sampsyo refined
the PR in review taught me a lot about the codebase's internal
invariants and style norms.

Together, the two PRs gave me a cross-section: one at the "web UI" edge
and one at the "data model" core.
