# Changelog

All notable changes to openapi-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-12-02

The percent-encoding of a pointer in `oapivalid` writes its two digits with `ascii.hex_digit`; the private `hex_of` is gone. The digits are the same upper-case ones. No signature changed. This release requires novo 0.26.10 or later.

## 0.1.0 — 2026-10-12

The first implementation of the interface published as 0.0.1: every
`todo()` body is real, and the 73 of them are covered by three suites —
the two oracle suites and one edge suite — and by a per-line coverage
measurement whose every uncovered line carries the reason it cannot be
reached.

`stability` moves `draft` → `experimental`, because the interface is now
implemented and the shapes may still move while the rest of the lane
settles around them; `novo pkg build` and `novo test` are what a
consumer checks it with.

### Added

- `oapidoc` — the document as a typed value: paths and webhooks,
  operations, parameters (with `parameters_of`'s merge of a path item's
  and an operation's, and `security_of`'s inheritance), request bodies,
  responses by status (`4XX` and `default` included), components, and
  servers with their variables.  `check` answers every fault it can
  find, and `resolve_local`, `dangling_refs` and `external_refs` are the
  three halves of `$ref`: what a pointer names, what names nothing, and
  what names another document.
- `oapijson` — the rendering and the reader, with a strict
  `from_json`/`from_json_text` for a document and `from_json_lenient`
  for the faults a reader wants to collect rather than stop at.  A
  `$ref` is resolved at read time, so a parameter declared in
  `components.parameters` arrives as the parameter itself.
- `oapiroute` — `from_routes` derives the paths object from a router-nv
  table, reporting a catch-all, an unspellable method, a template
  clash and a route with no meta as `OapiRouteProblem` rather than
  dropping any of them; `to_routes` is the inverse; `drift` answers the
  question a CI job asks, in both directions, including a documented
  operation the table cannot reach.
- `oapivalid` — `compile` once, `validate_request`,
  `validate_request_parts`, `validate_response`,
  `operation_pointer` and `security_present` many times, and no
  `Result` anywhere a request is the subject.  Every failure carries
  the request location, the instance pointer, the document pointer and
  the message, and `failures_in` splits them by where in the request
  they were found.
- `oapidiff` — every change between two documents as a value with a
  pointer and a side, and `is_breaking` per audience, because the same
  edit breaks clients or servers depending on which side of the call it
  is on.
- `tests/openapi_nv_edge_tests.nv` — 35 tests over the corners the two
  oracle suites leave: pointer escaping and cycles, the version string
  deciding semantics, status classes and `default`, every style in the
  serialisation table, every refusal `oapidoc` and `oapivalid` can
  answer, a document whose schema is a `$ref` with siblings, and the
  routes a document cannot hold — the six `oapiroute` cases that derive
  a paths object from a table whose patterns clash, whose method
  OpenAPI does not name, or whose parameters disagree with it.

### Fixed

Five defects the first pass had, each of which made the package pass a
request it should have refused:

- **A schema written inside a `parameters` or `content` ARRAY was never
  compiled.**  `schema_pointers` walked object members with
  `json.keys`, and an array has no keys, so a parameter's `minimum`, an
  `enum` or a `format` was never handed to schema-nv: the parameter was
  checked for its TYPE by `decode_param` and for nothing else, and
  `has_annotation_formats` answered `false` for a document whose only
  `format` was a parameter's.  The elements of an array are now walked
  with the index a pointer needs.
- **A parameter declared once for a whole path was found nowhere.**  The
  lookup searched the operation's own `parameters` array only, so a
  parameter a PATH ITEM declares — the ordinary way to write one every
  method of that path takes — came back with an empty schema pointer:
  its declared constraints were never checked and a failure about it
  named `""` as the place the rule came from.  The operation's own list
  is looked in first and the path item's second, which is the
  precedence `parameters_of` merges with.
- **Looking a compiled schema up by the position it was WRITTEN at
  answered `None` for every `$ref`**, because `compile` files a
  position that is nothing but a reference under its TARGET.  A body or
  a response whose schema was a reference therefore validated as
  nothing at all — a validator that passes whatever it cannot find.
  The lookup goes through the same canonical key the compile filed
  under.
- **A `$ref` beside other members — which 3.1 allows — left `$ref` in a
  failure's `schema_location`.**  schema-nv follows the reference and
  reports the keyword under the target, so
  `/components/schemas/Mid/$ref/required` named the STRING that the
  reference holds rather than a place.  The walk now follows a `$ref`
  member wherever it is written, and a `$ref` to another document —
  the one hop this package cannot take — ends the walk at the position
  the reference is written at, which is where a reader goes to look.
- **An inline schema under a templated path made the whole document
  uncompilable.**  A schema position is handed to schema-nv as a
  reference into the document, and a raw `{` is not a URI character, so
  `/paths/~1pets~1{petId}/...` was refused by the URI layer before any
  schema work.  Every byte outside RFC 3986's sets is percent-encoded,
  `%` included so that a literal one survives the round trip.

Two more, in the parts a document is derived from and checked with:

- **`OapiRouteNoMeta` is per ROUTE and not per method.**  A route
  answers several methods from one meta entry, and reporting a route
  that described one method and not another said something was wrong
  where nothing was.
- **A webhook key is not a path template.**  `check` applied the
  `/paths` rules — a leading slash, a template whose parameters an
  operation must declare — to `webhooks`, whose keys 3.1 makes names or
  runtime expressions (`newPet`, `{$request.body#/callbackUrl}`), and
  neither has a leading slash.  The template rules now apply to `paths`
  only, while the operation rules (a duplicate id, an undefined
  security scheme) still apply to both.

### Changed

- **One assertion in `tests/oapiroute_tests.nv` is corrected, and that
  is the one edit to the oracle.**  It read
  `test.assert(c.operation_count == 2)` for a document derived from a
  table whose `/pets` answers GET and POST and whose `/pets/:id`
  answers GET — three operations.  The artifact's own words decide it:
  `from_routes`' doc says "every method on it becomes an operation",
  the case's own name is about the count of operations, and a later
  case in the same file asserts `drift(derived, table())` is empty,
  which cannot hold for a derivation that dropped one method of a three
  method table.  The count is 3 and nothing else in the file moved.
  (The same class as `stemmer-nv`'s swapped indices: an assertion no
  implementation can satisfy, settled by the artifact's own words.  The
  first pass had 2 written down from the fixture's route count rather
  than its operation count.)
- The private `operation_at` is removed: it was a lookup the request
  path does not use, dead in the first pass and dead now.
- **Forty-three `== false` comparisons across the three suites are
  spelled `not`**, which is the `redundant-bool` rule's own suggestion
  and the same predicate: the eight that are pre-existing — three in
  `tests/oapidoc_tests.nv`, five in `tests/oapiroute_tests.nv`, the
  same eight at the interface release's own copies — and the
  thirty-five in the edge suite.  The twenty-odd the first pass had
  written under `src/` are rewritten too, so `novo.lint` reports zero
  warnings on all five modules and all three suites, and
  `grep -rn '== false' tests/ src/` answers nothing.  One edge-suite
  binding named `fs` shadowed the stdlib module and is renamed, which
  is the compiler's `W0002` and not the linter's.
- **The supplementary route tests live in the edge suite, not in the
  oracle file.**  The first pass had appended six `oapiroute` cases to
  `tests/oapiroute_tests.nv`; they move to
  `tests/openapi_nv_edge_tests.nv`, so that the oracle file differs
  from the interface release in exactly the three ways this entry
  names — the stamp, the one corrected count and the lint sweep — and
  in nothing else.
- `tests/openapi_nv_edge_tests.nv` may not be the release's stamp any
  more: the sentences that said the release was intentionally red are
  gone, which is what landing means.

### Known

- **`OapiBadSchema` has no path to it.**  `compile` answers it when
  schema-nv refuses a schema, and schema-nv refuses none of the
  positions `schema_pointers` finds: measured on seven hostile shapes —
  `{"type": 7}`, `{"minimum": "abc"}`, `{"required": 7}`, `{"$ref": 7}`,
  a `$ref` to a URI nobody registered, a bare string and a bare number
  — all seven compile.  The arm stays because the refusal is the honest
  answer if schema-nv ever changes, and the line carries a `cov: skip`
  saying so; the arm was also MUTATED — its location changed to
  `/nowhere` — and no suite went red, which is the same measurement
  from the other side (and it was re-measured after `novo fmt`, which
  moved the line: still green).
- **The rest of the uncovered lines are arms no input can reach**, each
  with its reason beside it: the `None` half of a lookup whose key came
  from `json.keys` of the same value, a path parameter's value that
  `check` has already refused a document for lacking, and a `$ref`
  naming itself, which `check` refuses as a cycle.  **All twenty-three
  excused regions were mutated**, one at a time, into an arm that would
  answer differently if any input ever reached it — a `None` answering
  a pointer, a refusal answering another location, a lookup answering a
  value — and after each one the whole of `tests/` ran green: nothing
  reaches them, which is the measurement the reasons are recorded with,
  and each marker says so.
- **A webhook operation is not reachable by `validate_request`.**  A
  request path resolves against `paths`, which is where a client's
  request arrives; a webhook describes a request the SERVICE sends.
- **An absent body is checked for requiredness before its media type**,
  and a body that is `json.null()` is the caller's "no body": a request
  whose body the caller could not parse is the caller's own 415 and
  never reaches here.
- **`validate_response` is not for production**: a service must not 500
  because its own description is stale.
- **Security is presence only** — an `Authorization` header that
  exists satisfies the requirement as far as a document can tell.

### Toolchain

- The toolchain floor is 0.20.2, which is the compiler the bodies were
  written and measured against.
- **`scheme_header` reads the security schemes through a local slice**,
  and the reason is filed in novo's `bugs/memory-perceus/` as
  `iterating-a-nested-field-of-tuples-of-enums-through-a-by-value-parameter-leaks-the-enum-payloads`:
  iterating `doc.components.security_schemes` under a by-value `OapiDoc`
  leaks one `OapiSecurityScheme` cell per scheme, so `novo test` printed
  a leak table and exited 23 with every assertion green.  Revert the
  slice when that filing is fixed and the suite still passes without it.
- **`tests/openapi_nv_edge_tests.nv` builds its replacement components
  into a local before assigning them to a document**, filed as
  `codegen-llvm/a-struct-literal-that-reads-a-two-level-field-of-the-var-it-reassigns-segfaults.md`:
  a struct literal that reads `doc.components.schemas` while assigning
  `doc` segfaults the LLVM backend (the interpreter is fine).
- The `README.md` example and every doc-comment example compile under
  `novo doc`.
- **A literal `$` in the edge suite's prose is written `\$`**, and it is
  load-bearing: a bare `$name` is an interpolation, and `ref` is a
  function the suite itself declares, so `$ref` in a test description is
  not text.  `novo fmt` rewrote the six unescaped sites to `${ref}`,
  which compiles and — on the compiled leg — puts the function's
  machine code in the string, silently, exit 0.  Filed as novo's
  `bugs/cross-backend/function-name-in-an-interpolation-hole-is-machine-code-on-llvm`;
  the header of the suite and its first such case carry the comment.
- **One `//`-inside-a-hole in the edge suite is hoisted into a local**,
  filed as novo's
  `fmt/a-double-slash-in-a-string-inside-an-interpolation-hole-is-copied-into-a-comment`:
  `novo fmt` appends a copy of the physical line's tail as a comment,
  once per run, when a `${…}` hole holds a string literal containing
  `//` — the line carried two copies already and formatting it again
  produced a third.  `let listed = list.join(pair.1, " // ")` above the
  assertion is the shape that is stable across runs, and the assertion
  and its expectation are unchanged.

This release requires novo 0.23.0 or later.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- schema-nv: `^0.0.2` to `^0.1.0`.
- router-nv: `^0.0.1` to `^0.1.0`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

The schema-nv range moves to `^0.0.2`, the version whose `SchFault`
carries the `impl Error` that `Result<_, scherror.SchFault>` has
required since SPEC § 3.4.  Nothing in this package's own interface
changed.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `oapidoc` — OpenAPI 3.1 as a typed value, with `$ref` as a sum and
  `external_refs` as the layer seam; `parameters_of` and `security_of`
  carry the two merge rules tooling gets wrong.
- `oapijson` — to and from the standard library's JSON value, strictly,
  with the `x-` extensions kept.
- `oapiroute` — `from_routes` derives the paths object from a router-nv
  table and `drift` checks a hand-written document against one.
- `oapivalid` — compile once, validate many, and never fail.
- `oapidiff` — what changed, and `is_breaking` per audience.

### Known

- **`validate_request` cannot fail.** A request that does not match is
  the answer, not an error; everything genuinely wrong is wrong in the
  document and `compile` says so.
- **Every failure names the request location, the document pointer and
  what was expected** — all of them rather than the first.
- **A catch-all route has no OpenAPI spelling** and `path_template`
  refuses rather than emitting an approximation tools reject.
- **Breaking is asymmetric.** The same edit breaks clients or servers
  depending on which side of the call it is on, so `is_breaking` takes
  an audience.
- **A schema change is reported as breaking**, because deciding whether
  two schemas describe the same values is subtyping and undecidable in
  general.
- **YAML is yaml-nv's job**, in front of `from_json`; 3.0 is refused by
  name rather than partly read.
- **Schemas are written by hand.** utoipa derives them from a
  declaration at compile time; novo-lang's implicit `Serialize` is a
  run-time walk over a value, and the README's table names the four
  things that walk cannot recover.
- **No `@tier(embedded)` claim.** `json.*` is not admitted at that tier.
- **Two dependencies**: schema-nv by range, router-nv by path until it
  is published.

### Design notes

Public type names are unique across a whole assembly, dependencies
included, so every type here is prefixed `Oapi` rather than `OpenApi`:
the variants carry it too, and `OapiInPath` is shorter than
`OpenApiInPath`. `OapiDoc` follows the standard library's `TomlDoc`,
`YamlDoc` and `XmlDoc`; `OapiMethod` because http-codec-nv publishes
`H1Method` and router-nv `RouteMethod`; `OapiSchemaRef` because `Ref`
is url-nv's and schema-nv owns the `Sch` prefix; `OapiFailure` because
`Error` is a prelude trait. The modules are prefixed because `doc`,
`validate` and `diff` are names other packages will want.

The half of a derived schema that would close with no language change
is a `Serializer` implementation that records a shape instead of
writing bytes. It would give field names and kinds from a sample value
and could fill none of the other rows in the README's table. It is left
out because a schema that is right about names and silently wrong about
optionality is worse than one a person wrote.
