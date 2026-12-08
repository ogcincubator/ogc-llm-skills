# Validation

Building Blocks have automated validation built into the postprocessing pipeline. This file covers
how validation works, how to run it locally, and how to interpret results.

---

## What gets validated

Every JSON, JSON-LD, and Turtle file in `tests/`, every entry in `tests.yaml`, and every example
snippet in `examples.yaml` goes through the validation pipeline:

1. **JSON Schema validation** — if the block has a schema
2. **Semantic uplift** — JSON → `.jsonld` + `.ttl` (if context is present)
3. **SHACL validation** — against `shapes.shacl` / `shaclShapes` (if defined)
4. **Plugin validation** — if [validator plugins](validation-plugins.md) are configured

See [tests.md](tests.md) for how to declare test resources.
See [semantic/shacl.md](semantic/shacl.md) for SHACL details.

---

## Running locally

```bash
docker run -it --pull=always --rm --workdir /workspace \
  -v "$(pwd):/workspace" \
  ghcr.io/opengeospatial/bblocks-postprocess \
  --clean true \
  --base-url http://localhost:9090/register/
```

### Useful flags

| Flag | Description |
|------|-------------|
| `--clean true` | Delete old `build/` before running |
| `--log-level DEBUG` | Verbose output: annotation steps, uplift, SHACL evaluation |
| `--filter <id-or-path>` | Process only one block (by identifier or path to `bblock.json`) |
| `--fail-on-error false` | Continue past errors instead of aborting (omit in CI) |
| `--steps <list>` | Comma-separated subset of steps: `annotate,jsonld,tests,transforms,doc,register` |
| `--skip-permissions true` | Skip interactive prompts for transforms/plugins (required for agent or CI runs) |

For a full flag reference and iterative workflow examples see [local-iteration.md](local-iteration.md).

Running the module directly (without Docker) also works if dependencies are installed:

```bash
python -m ogc.bblocks.bootstrap --clean true --log-level DEBUG
```

---

## Validation output

Results are written to `build/tests/`:

```
build/tests/
  report.html                           # summary report (linked from generated docs)
  report.json                           # machine-readable summary
  <block-id>/
    <testcase>.jsonld                   # uplifted JSON-LD
    <testcase>.ttl                      # uplifted Turtle
    <testcase>.validation_passed.txt    # SHACL report (pass)
    <testcase>.validation_failed.txt    # SHACL report (fail)
```

Open `build/tests/report.html` in a browser for the easiest overview.

### `report.json` structure — don't read it top to bottom

`report.json` is large (one entry per test resource, including every passing step). Never `cat`/`Read`
the whole file — query it with `jq` instead:

```
{
  "summary": { "total": 25, "passed": 23, "failed": 2, "result": false },
  "bblocks": {
    "<bblock-id>": {
      "bblockId": "<bblock-id>",
      "result": false,
      "counts": { "total": 1, "passed": 0, "failed": 1 },
      "items": [
        {
          "source": { "type": "EXAMPLE", "filename": "...", "exampleIndex": 1, "snippetIndex": 1 },
          "result": false,
          "sections": [
            { "name": "FILES", "entries": [ { "op": "...", "isError": false, "message": "..." } ] },
            { "name": "JSON_SCHEMA", "entries": [ { "op": "validation", "isError": true, "message": "...", "errorMessage": "..." } ] },
            { "name": "SHACL", "entries": [ { "op": "shacl-result", "isError": true, "severity": "error", "focusNode": "...", "resultPath": "...", "sourceShapeDescription": "...", "resultMessage": "...", "message": "..." } ] }
          ]
        }
      ]
    }
  }
}
```

Entries may also carry `"severity": "info" | "warning" | "error"` (SHACL results and the allowed-empty-graph note);
an entry with `"isError": false` and `"severity": "warning"` is advisory and did **not** fail the block. Each item
and each block also has `"hasWarnings": true` when it passed but has at least one such warning, so a passing block
may still be worth a look: `jq '[.bblocks | to_entries[] | select(.value.hasWarnings) | .key]' build/tests/report.json`.

Every entry with `"isError": true` is an actual failure; everything else (the majority of the file) is
passing-step noise. Go straight to the failures:

```bash
# 1. Overall pass/fail counts
jq '.summary' build/tests/report.json

# 2. Which blocks failed
jq '[.bblocks | to_entries[] | select(.value.result == false) | .key]' build/tests/report.json

# 3. For one failing block, only the failed items + which sections failed in each
jq '.bblocks["<bblock-id>"].items[] | select(.result == false) |
    {source: .source.filename, failedSections: [.sections[] | select(.entries[].isError) | .name]}' \
  build/tests/report.json

# 4. The actual error entries for one block (skips all passing steps)
jq '.bblocks["<bblock-id>"].items[].sections[].entries[] | select(.isError == true)' \
  build/tests/report.json
```

A `JSON_SCHEMA` error entry carries `errorMessage` (the jsonschema exception message) and `exception`
(the exception class). Each SHACL result is its own entry (`op: "shacl-result"`) with its own `severity` and `isError`, and structured fields: `focusNode`, `resultPath`, `sourceConstraintComponent`, `sourceShapeDescription` (which shape produced it), `value` and `resultMessage`; `message` has the same information as readable text. A single `op: "shacl-report"` entry per SHACL file summarizes the counts and carries `graph` (the full SHACL report as Turtle).

### Drilling into `anyOf` / `oneOf` failures

When the failing keyword is a combinator, `errorMessage` reports only the top level ("... is not
valid under any of the given schemas") followed by the whole sub-schema and instance — the actual
cause (a missing property, a pattern mismatch) is buried in the per-branch errors, which the report
does not list. Re-validate locally against the annotated schema and print the leaf errors of every
branch:

```python
import json, sys, urllib.request, yaml
from jsonschema import Draft202012Validator
from referencing import Registry
from referencing.jsonschema import DRAFT202012

def retrieve(uri):  # map your own build's URLs to local files here if they aren't published yet
    return DRAFT202012.create_resource(yaml.safe_load(urllib.request.urlopen(uri).read()))

schema_url, instance_file = sys.argv[1:3]   # annotated schema URL, test output instance
validator = Draft202012Validator({'$ref': schema_url}, registry=Registry(retrieve=retrieve))

def leaves(errors):
    for e in errors:
        if e.context:
            leaves(e.context)
        else:
            print(list(e.absolute_path), e.message[:160])

leaves(validator.iter_errors(json.load(open(instance_file, encoding='utf-8'))))
```

Use the instance copied into `build/tests/<block path>/` (after any example preprocessing) and the
annotated schema (`build/annotated/.../schema.json`), not the source schema. Branches that fail only
because they are the wrong alternative (e.g. `'Feature' was expected` for a collection) are noise;
the error that appears under the branch that *should* match is the cause.

### Spotting SHACL shapes that pass vacuously

A SHACL shape that matches no nodes can't fail, so a shape can "pass" every test while checking nothing
(wrong `sh:targetClass`, a class the uplift never emits, a typo in a namespace, ...). To catch this, the
`SHACL` section of each item also records, per SHACL file, every shape that was evaluated and the focus
nodes it was evaluated on. These entries have no `op`; they carry `shaclFile` and `focusNodes`:

```json
{
  "shaclFile": "https://.../features/feature/shapes.shacl",
  "focusNodes": {
    "geojson:FeatureShape":  { "nodes": ["<http://example.com/features/f1>"] },
    "geojson:GeometryShape": { "nodes": [] },
    "geojson:GeometryShape/sh:or/rdf:first": { "nodes": [] }
  },
  "isError": false,
  "message": "Focus nodes for ...:\n - Shape geojson:GeometryShape: *none*\n - ..."
}
```

Nested shapes (inside `sh:or`, `sh:and`, property shapes, ...) are listed too, keyed by their path from
the parent shape. An empty `nodes` list (`*none*` in the `message`) means the shape was never exercised
by that test resource. List them per test resource with:

```bash
jq '[.bblocks[].items[] | {src: .source.filename, empty: [.sections[] | select(.name=="SHACL") | .entries[] | select(.focusNodes) | .focusNodes | to_entries[] | select(.value.nodes|length==0) | .key]}] | map(select(.empty|length>0))' \
  build/tests/report.json
```

An empty list is a lead, not proof of a bug: reusable or nested shapes are often only reached indirectly
(via `sh:node`, `sh:or`, ...) and legitimately show no direct focus nodes, and a shape may simply not be
relevant to a given example. But a top-level shape that is empty for *every* example and test case is
probably never being tested — add or fix an example so it targets real nodes (and, ideally, a failing
test that trips it).

If `jq` isn't installed locally, the postprocessing pipeline already requires Docker, so run the same
queries through the `jq` image instead of reading the raw file:

```bash
docker run -i --rm stedolan/jq '.summary' < build/tests/report.json
```

Any of the queries above work the same way — pipe `report.json` in on stdin and pass the filter as the
image's argument instead of a trailing filename.

---

## Interpreting errors

### JSON Schema errors

```
Validation error: 'coordinates' is a required property
  Instance: examples/my-example.json
  Schema: build/annotated/my.block/schema.json
```

Check:
- Is the instance missing a field declared as `required` in the schema?
- Is a `$ref` resolving to the wrong schema? Check the annotated schema at `build/annotated/...`.

### Uplift errors

```
Error during JSON-LD uplift: ...
```

The JSON-LD context may be malformed or conflict with the JSON structure. Use the
[JSON-LD Playground](https://json-ld.org/playground/) with the **assembled context** (from `build/`)
to debug interactively.

### SHACL errors

```
Validation report:
  sh:result [
    sh:resultSeverity sh:Violation ;
    sh:focusNode <...> ;
    sh:resultPath ex:hasValue ;
    sh:resultMessage "Less than 1 values on <...>->ex:hasValue"
  ]
```

The node and path tell you which subject and predicate violated the constraint. Check:
- Is the property being uplifted correctly? (Check the `.ttl` file)
- Is the SHACL closure missing a vocabulary term that the shape depends on?

---

## Common pitfalls

| Problem | Likely cause |
|---------|-------------|
| Schema validation passes but SHACL fails | The JSON-LD context maps properties to unexpected URIs; inspect the `.ttl` output |
| SHACL reports unknown class / property | Missing SHACL closure; add the vocabulary file to `shaclClosures` |
| `$ref` not resolving | The referenced block's register is not listed in `bblocks-config.yaml` imports, or the identifier is wrong |
| Annotated schema missing `x-jsonld-*` | The property is inside a `$ref` that wasn't resolved; check `build/annotated/.../schema.json` |
| Uplift produces no triples | Context file is not linked; check that `context.jsonld` exists or `ldContext`/`x-jsonld-context` is set |

---

## Online debugging tools

- [JSON Schema validator](https://www.jsonschemavalidator.net/) — paste schema + instance
- [JSON-LD Playground](https://json-ld.org/playground/) — test context + document, see expanded RDF
- [SHACL Validator](https://shacl-play.sparna.fr/play/validate) — test shapes against a Turtle file
