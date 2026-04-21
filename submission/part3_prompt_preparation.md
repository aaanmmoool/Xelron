# Part 3 - Prompt Preparation Document

> **Integrity Declaration.** I declare that all written content in this
> assessment is my own work, created without the use of AI language models
> or automated writing tools. All technical analysis and documentation
> reflects my personal understanding and has been written in my own words.

**PR chosen:** [beets PR #3877 - *Web readonly*](https://github.com/beetbox/beets/pull/3877)

> I picked #3877 over #4199 because the web-readonly feature is
> conceptually straightforward (a Flask guard clause + config plumbing),
> yet has enough moving parts - backwards-incompatible defaults, the
> beets-config-to-Flask-config bridge, the test matrix of
> readonly �- HTTP-method - that writing a solid prompt requires careful
> specification. The duplicate-keys PR (#4199) touches deeper internals
> (importer pipeline, dbcore query construction, computed fields) and
> would need a much longer context block to specify well; the web PR sits
> in a sweet spot of scope.

---

## 3.1.1 Repository Context

Beets is a command-line music library manager written in Python. Users
run `beet import /path/to/music` and the tool looks each album up on
MusicBrainz, rewrites file tags to match, and moves files into a clean,
user-configured directory layout. The library metadata is persisted in a
local SQLite database, and a compact query language
(`beet ls artist:beatles year:2000..`) lets users search, filter, modify
and remove items from the command line.

Beets has a rich **plugin ecosystem**. Plugins are Python classes that
subclass `BeetsPlugin` and live under the `beetsplug/` directory. They
can register CLI subcommands, event listeners, custom query types and web
endpoints. One such plugin is the **web plugin** (`beetsplug/web.py`),
which starts a small Flask server on the user's machine and exposes a
REST API over the library. External clients - mobile apps, media servers,
browser UIs - can query items and albums, modify tags (`PATCH`) and
delete entries (`DELETE`) over HTTP.

The web plugin's configuration lives under the `web:` section of
`config.yaml`, beets' central YAML configuration file. Configuration is
managed by the `confuse` library (originally developed as part of beets),
which gives each plugin a namespace and lets them declare typed defaults.

The target users are hobbyist music collectors who run beets on a
personal machine or a home server. Security was historically not a
priority because the web plugin was assumed to be used only on localhost,
but issue [#3870](https://github.com/beetbox/beets/issues/3870) flagged
the risk: on a shared home network, any device can hit the web plugin's
endpoints and corrupt or delete the library.

## 3.1.2 Pull Request Description

Before this PR, the web plugin accepted every valid HTTP request it
received - `GET`, `PATCH` and `DELETE` - with no access control at all.
A user enabling the web plugin to browse their library from a phone was
also unwittingly exposing write and delete endpoints to the entire
network. Issue #3870 proposed a simple fix: add a `readonly`
configuration toggle.

This PR implements that toggle. Specifically:

- A new **boolean config option `readonly`** is added to the `web:`
  config block, defaulting to `True`.
- When `readonly` is true, every `DELETE` and `PATCH` request handler
  immediately returns **405 Method Not Allowed** without touching the
  database.
- When `readonly` is set to `false` (via `readonly: no` in
  `config.yaml`), the existing write/delete behaviour is restored.
- This is an **intentional backwards-incompatible change**: before this
  PR, write operations worked out of the box; after it, users who need
  them must explicitly opt in. The PR discussion in #3870 agreed that
  safe-by-default was the right call.

The previous behaviour was *"all HTTP methods work unconditionally."*
The new behaviour is *"GET always works; DELETE and PATCH require
`readonly: no` in the config."*

Implementation-wise, the PR:
1. Modifies `beetsplug/web.py` to read `self.config['readonly']` in the
   plugin's `__init__` and propagate it to Flask's `app.config`.
2. Adds a guard clause to each `PATCH` and `DELETE` handler.
3. Adds extensive test coverage in `test/test_web.py`.
4. Documents the option in `docs/plugins/web.rst`.
5. Adds a changelog entry.

## 3.1.3 Acceptance Criteria

- ✓ **Default is read-only.** A fresh install with no `web:` config
  block must default to `readonly: true`. GET requests must succeed;
  DELETE and PATCH requests must return HTTP 405.
- ✓ **Opt-in write access.** Setting `readonly: no` in `config.yaml`
  must re-enable DELETE and PATCH for both items and albums.
  Responses must be 200 (or 204) on success, and the database must
  reflect the change (e.g. a deleted item must no longer appear in
  subsequent GET queries).
- ✓ **Item DELETE - readonly off.** `DELETE /item/<id>` must remove the
  item from the database and return a success status.
- ✓ **Item DELETE - readonly on.** `DELETE /item/<id>` must return 405
  and the item must remain in the database.
- ✓ **Album DELETE - readonly off.** `DELETE /album/<id>` must remove
  the album and its items, returning a success status.
- ✓ **Album DELETE - readonly on.** `DELETE /album/<id>` must return 405
  and the album must remain intact.
- ✓ **Item PATCH - readonly off.** `PATCH /item/<id>` with a JSON body
  must update the specified fields in the database.
- ✓ **Item PATCH - readonly on.** `PATCH /item/<id>` must return 405
  and the item must not be modified.
- ✓ **Album PATCH - readonly off.** `PATCH /album/<id>` with a JSON
  body must update the specified fields.
- ✓ **Album PATCH - readonly on.** `PATCH /album/<id>` must return 405
  and the album must remain unchanged.
- ✓ **GET operations unaffected.** All GET endpoints (`/item/`, `/item/<id>`,
  `/album/`, `/album/<id>`, `/item/<id>/file`, etc.) must behave
  identically regardless of the `readonly` setting.
- ✓ **Config reads from file.** The `readonly` value must be read from
  the user's actual `config.yaml`, not just from Flask's internal
  config dict. (This was the bug caught during review.)
- ✓ **Documented.** `docs/plugins/web.rst` must describe the `readonly`
  option including its default value and the breaking-change note.
- ✓ **Changelog updated.** A changelog entry must exist under the
  relevant release section.
- ✓ **Test suite green.** All new and existing `test/test_web.py` tests
  must pass, including when run with `--random-order` (the initial
  implementation had a test-ordering dependency that was fixed).

## 3.1.4 Edge Cases

1. **Config key absent.** If the user has a `web:` section but does not
   mention `readonly` at all, the default (`True`) must kick in. The
   plugin's `self.config.add()` call handles this, but the prompt should
   verify it explicitly.

2. **Config key has a non-boolean value.** What happens if the user
   writes `readonly: maybe` or `readonly: 2`? The `confuse` library's
   `.get(bool)` will raise a `ConfigTypeError`. The prompt should
   specify whether to crash, warn, or fall back to the safe default.

3. **Multiple Flask app instances.** The web plugin creates its Flask
   app lazily. If any code path creates a second app instance without
   going through the plugin's setup, it will not have `READONLY` set
   in `app.config` and all methods will be allowed. The prompt should
   note this coupling.

4. **CORS / pre-flight OPTIONS requests.** If a browser-based client
   issues an `OPTIONS` pre-flight request, the readonly guard must not
   block it - `OPTIONS` is a read operation. The current implementation
   only guards `DELETE` and `PATCH`, so this should be fine, but the
   prompt should call it out for verification.

5. **PUT, POST and other HTTP methods.** The beets web plugin currently
   does not define `PUT` or `POST` handlers, but Flask will return 405
   for undefined methods anyway. If future work adds `POST` (e.g. for
   creating items), the `readonly` guard should also cover it. The
   prompt should flag this as a design question.

6. **Test ordering and global state.** The initial implementation leaked
   the `readonly` flag between tests because Flask's `app.config` is
   global. The fix was to set the flag explicitly in each test's setup.
   The prompt should require that tests are ordering-independent.

7. **Hot reloading config.** If the user changes `readonly` in
   `config.yaml` while the server is running, the change will not take
   effect until the server is restarted, because the config is read once
   during plugin init. The prompt should note this as an accepted
   limitation.

## 3.1.5 Initial Prompt

Below is the prompt I would provide to implement this PR from scratch.

---

> **Task:** implement a `readonly` configuration toggle for the existing
> `web` plugin in the `beets` music library manager, matching the scope
> of upstream PR #3877.
>
> **Context.** `beets` is a Python CLI tool that manages a music library
> backed by SQLite. The `web` plugin (`beetsplug/web.py`) exposes a REST
> API via Flask. Currently it defines `GET`, `PATCH` and `DELETE`
> endpoints for items and albums. There is no access control - any HTTP
> client on the network can modify or delete data. The plugin reads its
> config from `beets.config['web']` (powered by the `confuse` library).
> The Flask app object is created inside the plugin and served with the
> built-in development server.
>
> **What to build.**
>
> 1. Add a new boolean config option `readonly` under `web:`, defaulting
>    to `True`. Declare it via `self.config.add({'readonly': True})` in
>    `WebPlugin.__init__`.
>
> 2. During Flask app creation, copy the value into Flask's config:
>    `app.config['READONLY'] = self.config['readonly'].get(bool)`.
>
> 3. At the top of every `PATCH` and `DELETE` route handler, add:
>    ```python
>    if app.config['READONLY']:
>        return flask.abort(405)
>    ```
>    Do **not** block `GET` or `OPTIONS` requests.
>
> 4. Ensure that if the user's `config.yaml` has no `readonly` key at
>    all, the default (`True`) is used - i.e. safe-by-default.
>
> 5. Add tests to `test/test_web.py` covering the full matrix:
>    - DELETE item with readonly on → 405, item still in DB
>    - DELETE item with readonly off → success, item gone
>    - DELETE album with readonly on → 405, album intact
>    - DELETE album with readonly off → success, album gone
>    - PATCH item with readonly on → 405, item unchanged
>    - PATCH item with readonly off → success, item updated
>    - PATCH album with readonly on → 405, album unchanged
>    - PATCH album with readonly off → success, album updated
>    - All GET endpoints work the same in both modes
>
>    Make each test self-contained: set the `readonly` flag in the test's
>    own setup, not in a shared fixture, so that `--random-order` does
>    not cause failures.
>
> 6. Update `docs/plugins/web.rst` to document the new option. Include:
>    - The option name, type (boolean), and default value (`yes`).
>    - An explanation that this is a **breaking change**: users who used
>      `PATCH` or `DELETE` before must now set `readonly: no`.
>    - An example config snippet.
>
> 7. Add a changelog entry in `docs/changelog.rst` crediting
>    @GrahamCobb, linking to issue #3870, and noting that the default
>    has changed.
>
> **Acceptance criteria.** Every bullet in section 3.1.3 of this
> document must be satisfied. Pay particular attention to:
> - The config value must be read from the beets config file, not only
>   from Flask's internal config.
> - The default must be read-only.
> - Tests must be order-independent.
>
> **Edge cases to think about:**
> - Missing `readonly` key in config → must default to `True`.
> - Non-boolean config values → let `confuse` raise `ConfigTypeError`.
> - `OPTIONS` pre-flight requests must not be blocked.
> - Future `POST`/`PUT` handlers should be flagged for readonly coverage
>   but are out of scope for this PR.
>
> **Testing requirements.** Run `pytest test/test_web.py` locally. Also
> run with `pytest --random-order test/test_web.py` to verify no
> ordering dependency. Check the project's linting rules (flake8/ruff)
> and keep the suite green.
>
> **Style requirements.** Match the existing `beetsplug/web.py` style:
> PEP-8, Flask idioms, `self._log` instead of `print()`. The plugin
> already uses `flask.abort()` for error responses in other places -
> follow that pattern.
>
> When you are done, produce a brief summary listing the files changed,
> the test count, and any follow-up work (such as extending the guard
> to future POST handlers or adding per-endpoint granularity).
