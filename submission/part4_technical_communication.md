# Part 4 - Technical Communication

> **Integrity Declaration.** I declare that all written content in this
> assessment is my own work, created without the use of AI language models
> or automated writing tools. All technical analysis and documentation
> reflects my personal understanding and has been written in my own words.

## Reviewer's question

> *"Why did you choose this specific PR over the others? What made it
> comprehensible to you, and what challenges do you anticipate in
> implementing it?"*

## My response

I chose the **web-readonly PR (#3877)** for the prompt preparation
exercise after spending time with all ten PRs. The short answer is that
#3877 occupies a sweet spot: it is architecturally simple enough that I
could trace every change end-to-end in one reading, yet interesting
enough to produce a non-trivial prompt with real acceptance criteria and
genuine edge cases.

What made it click for me specifically is that the PR lives entirely
inside the **web plugin** and its test file - it does not fan out into
the importer, the autotagger, or the dbcore query system, all of which I
would need deeper familiarity with to write about honestly. It also
maps neatly onto patterns I already know well from my own work: Flask
route handlers, boolean config flags, backwards-incompatible default
changes and the discipline of writing order-independent tests. When I
read the diff, every line had an obvious "why" behind it, and I could
immediately picture the user scenario (someone browsing their library
from a phone on the same Wi-Fi and accidentally hitting a DELETE
endpoint).

I deliberately passed on some of the more technically ambitious PRs.
**#4199 (configurable duplicate keys)** was my close second choice, but
it touches the **importer pipeline** - one of the most complex and
stateful parts of beets - and involves subtle questions about computed
fields, temporary model instances, and `None`-valued metadata that I did
not feel I could specify precisely enough in a prompt without risking
under-specification. I could *read* and *understand* that PR, but
turning it into a prompt that a model could execute faithfully would have
required me to embed a lot of importer-internal context that sits
outside my comfort zone. The parallel-replaygain PR (#3478) and the
MPD-protocol PR (#3214) had similar issues: their scope is clear in
English, but specifying the exact threading semantics or protocol
version compatibility in a prompt would be error-prone.

The challenges I anticipate for #3877 are mostly around the **edges**:

1. **The config-to-Flask bridge.** The initial implementation forgot to
   copy the beets config value into Flask's `app.config`, which meant
   the flag was always stuck at True regardless of what the user wrote in
   `config.yaml`. I would mitigate this by writing an integration test
   that explicitly sets `readonly: no` in a temporary config file and
   verifies that a PATCH request succeeds - not just a unit test that
   manipulates `app.config` directly.

2. **Test ordering.** Flask's `app.config` is global, so mutating it in
   one test can leak into others. The fix is to set the flag in each
   test's own setup method rather than relying on class-level state.
   I would enforce this by running the test suite with `--random-order`
   as part of CI.

3. **Future extensibility.** The current implementation guards only
   PATCH and DELETE, but if someone later adds a POST endpoint (e.g.
   for creating items), they need to remember to add the same guard.
   There is no enforcement mechanism - no middleware, no decorator -
   just convention. I would note this as a follow-up candidate in the
   PR description and consider adding a `@readonly_guard` decorator to
   make the pattern self-documenting.
