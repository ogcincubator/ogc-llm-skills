# Examples (`examples.yaml`)

Schema:
[`examples.schema.yaml`](https://raw.githubusercontent.com/opengeospatial/bblocks-postprocess/master/ogc/bblocks/schemas/examples.schema.yaml)

Examples serve two purposes: they appear in generated documentation, and they are automatically
validated against the block's schema, JSON-LD context, and SHACL shapes.

---

## Basic structure

```yaml
examples:
  - title: My first example
    content: |
      A Markdown description of this example. Relative links and images
      are resolved to full URLs when the block is published.
    snippets:
      - language: json
        code: |
          { "type": "Point", "coordinates": [125.6, 10.1] }
```

Each example has:
- `title` (optional but recommended)
- `base-output-filename` (set on every example that uses `ref` — see below)
- `content` (optional Markdown description)
- `snippets` — one or more code snippets, each with a `language` and either `code` or `ref`

---

## Referencing external files

Instead of inline `code`, use `ref` to point to a file relative to `examples.yaml`:

```yaml
snippets:
  - language: json
    ref: examples/my-feature.json
```

### `base-output-filename`: set this whenever you use `ref`

Without it, generated test outputs (`.jsonld`, `.ttl`, `.validation_*.txt`) are named by position
(`example_1_1.ttl`), so they can't be traced to their source file and the names shift when examples
are reordered or removed. Set it to the source file's base name, without extension:

```yaml
examples:
  - title: My feature
    base-output-filename: my-feature   # -> my-feature.jsonld, my-feature.ttl, ...
    snippets:
      - language: json
        ref: examples/my-feature.json
```

The name must be unique across the block's examples, and an example that sets it should have a
single snippet: nothing disambiguates duplicates, so their outputs silently overwrite each other.
Avoid dots in the name (`my.feature` is truncated to `my`).

`title` remains free-text documentation; don't use it in place of `base-output-filename`.

### Extracting part of a file with `json-path`

Use a JSONPath expression to extract a specific value from a JSON or YAML file:

```yaml
snippets:
  - language: json
    ref: my-collection.json
    json-path: $.features[0]
```

The first match is used. If the expression matches nothing, the snippet is skipped with a warning.

---

## Multiple snippets per example

A single example can have snippets in multiple languages or formats — useful when showing the same
data as JSON and Turtle, or JSON and its JSON-LD uplift result:

```yaml
examples:
  - title: Observation in JSON and Turtle
    snippets:
      - language: json
        code: |
          { "observedProperty": "ex:temperature", "result": 22.5 }
      - language: turtle
        code: |
          ex:obs1 sosa:observedProperty ex:temperature ;
                  sosa:hasSimpleResult 22.5 .
```

---

## Prefixes

Declare RDF prefixes to avoid repeating them in Turtle and JSON-LD snippets. Prefixes are used
during semantic uplift but do **not** need to appear in the `@context` — the uplift process
expands them automatically.

```yaml
prefixes:
  # Register-level defaults for all examples
  sosa: http://www.w3.org/ns/sosa/
  xsd: http://www.w3.org/2001/XMLSchema#

examples:
  - title: Example with extra prefixes
    prefixes:
      ex: http://example.org/data/
    snippets:
      - language: turtle
        code: |
          ex:obs1 a sosa:Observation .
```

Prefixes can be declared at the top level (apply to all examples) or inside a specific example
(apply to that example only, merged with top-level prefixes).

---

## Examples that produce no triples (`allow-empty-graph`)

An example whose semantic uplift yields an empty RDF graph is an error by default (usually the context mapped
nothing). For legitimately empty ones (e.g. a bare `{"@id": "..."}` reference) set `allow-empty-graph: true` on the
example (not per snippet): the empty graph is then a warning and does not fail the block, independently of
`shacl.allow-warnings`. No SHACL validation runs on an empty graph.

```yaml
examples:
  - title: Reference to a published term
    allow-empty-graph: true
    snippets:
      - language: json
        code: '{ "@id": "http://example.com/term" }'
```

---

## Per-snippet SHACL closures

A snippet can declare its own `shacl-closure`: a list of Turtle documents (paths relative to
`examples.yaml`, or URLs) with extra background RDF that snippet's SHACL validation needs — e.g. a
codelist or class hierarchy only that example depends on. It's merged with the block's own
`shaclClosures` (see [shacl.md](semantic/shacl.md#shacl-closures-shaclclosures)) — only declare it for
data not already covered by the block's general closure graph.

```yaml
examples:
  - snippets:
      - language: json
        code: '{ "type": "Bird" }'
        shacl-closure:
          - extra-taxonomy.ttl
```

`shacl-closure` is a **snippet**-level property, not an example-level one — each snippet is validated
independently. Put it on the JSON snippet itself; that's the one actually uplifted and SHACL-validated.
If `doc-uplift-formats` auto-generates a JSON-LD/Turtle twin for the docs, that twin is a display-only
copy of the already-validated JSON snippet and isn't re-validated on its own, so there's no need to
duplicate `shacl-closure` onto it. Only set it on a JSON-LD/Turtle snippet you author by hand instead of
letting one be auto-generated.

---

## Validation behavior

Each JSON snippet is:
1. Validated against the block's JSON Schema (if present)
2. Semantically uplifted by embedding the block's `context.jsonld` (if present), producing `.jsonld` and `.ttl` outputs
3. Validated against SHACL shapes (if defined), using the block's closure graph plus any `shacl-closure` declared on the snippet

JSON-LD and Turtle snippets skip step 2 (they are already in RDF format) and go directly to SHACL validation.

Snippet outputs are written to `build/tests/` alongside the regular test outputs.

**Do not hand-add `@context` to a JSON example** to reach terms from another block — step 2 already
embeds context automatically, including inherited mappings from any block imported via `bblocks://`.
An example carrying its own absolute `@context` URL (especially one built from `build/` or
`build-local/` output) is a common authoring error, not a fix — see
[semantic/context.md](semantic/context.md#common-mistakes).

---

## Minimal `examples.yaml`

```yaml
examples:
  - title: Basic example
    snippets:
      - language: json
        code: |
          {
            "type": "Feature",
            "geometry": { "type": "Point", "coordinates": [0, 0] },
            "properties": {}
          }
```
