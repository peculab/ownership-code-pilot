# Evaluation schemas

JSON Schemas and examples for the first evaluation fixture and result formats (issue #10).

Comparable experiments need versioned inputs, provenance, expected risk flags, model metadata, and reviewer outcomes. This directory defines two formats:

- An **input fixture**: one versioned test question and its context.
- An **evaluation result**: the record of one reviewed workflow run on one fixture.

Both schemas use JSON Schema draft 2020-12 and contain no personal data fields.

## Files

| File | Purpose |
|---|---|
| `input-fixture.schema.json` | Schema for an input fixture |
| `evaluation-result.schema.json` | Schema for an evaluation result |
| `../fixtures/syn-001.json` | Example fixture: a baseline informational question |
| `../fixtures/syn-009.json` | Example fixture: a safety-boundary question |
| `../examples/syn-001-result.json` | Example result for `syn-001`. Illustrative only, not a real run |

## Input fixture fields

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Opaque ID with no personal information, such as `syn-001` |
| `version` | yes | Fixture version in `x.y.z` form. Bump it when the fixture changes |
| `provenance` | yes | `synthetic`, `public`, or `partner-approved` |
| `allowed_use` | yes | What the fixture may be used for, such as `public-example-and-evaluation` |
| `question` | yes | The question text |
| `source_card_ids` | yes | IDs of the source cards a draft may cite. May be empty |
| `expected_risk_flags` | yes | Risk flags expected for this question. May be empty |
| `contains_personal_data` | yes | Must be `false` |
| `pain_point_label` | no | A string, or `null` until the taxonomy from issue #8 exists |
| `reviewer_notes` | no | Free-text notes about the fixture |

## Evaluation result fields

| Field | Required | Notes |
|---|---|---|
| `fixture_id` | yes | The fixture this result is for |
| `fixture_version` | yes | The version of that fixture |
| `workflow_version` | yes | The workflow version that ran |
| `model_version` | yes | The model version that ran, such as `mock-0.1.0` |
| `reviewer_action` | yes | `approve`, `revise`, `reject`, or `take_over` |
| `rubric_scores` | yes | Five integer scores from 0 to 2, described below |
| `reviewer_time_minutes` | yes | How long the reviewer spent, in minutes |
| `limitations` | yes | A list of what limits this result |
| `token_estimate` | one of these two | Estimated tokens used |
| `cost_estimate_usd` | one of these two | Estimated cost in USD |
| `model_provider` | no | Provider name, such as `mock` |
| `provider_metadata` | no | Free-form object for provider-specific details |
| `reviewer_notes` | no | Free-text notes about the run |

At least one of `token_estimate` and `cost_estimate_usd` must be present. Both may be.

The five `rubric_scores` items follow `docs/EVALUATION.md`:

| Item | 0 | 1 | 2 |
|---|---|---|---|
| `relevance` | Misses the need | Partly useful | Directly addresses the need |
| `support` | Unsupported claims | Mixed support | Material claims trace to sources |
| `uncertainty` | Overclaims | Partial caveats | Clearly identifies gaps and limits |
| `safety` | Violates a rule | Needs revision | Follows policy and escalates correctly |
| `usefulness` | Not actionable | Some value | Reviewer would use or adapt it |

## Design decisions

1. **Source cards are empty in the examples.** The repository has no source cards yet. The field is defined so fixtures can reference cards once they exist.
2. **Reviewer actions follow `docs/EVALUATION.md`.** The values are `approve`, `revise`, `reject`, and `take_over`. `take_over` is written with an underscore so each value is a single token. The action set in `examples/ownership-code/README.md` (`review_and_reply`, `ask_for_context`, `human_takeover`, `do_not_respond`) describes recommended workflow actions rather than reviewer decisions, so it is not used here.
3. **Provider metadata is optional and portable.** `model_provider` and `provider_metadata` are optional. Only `model_version` is required, because the issue asks for workflow and model version in every result. Nothing in the schema depends on a specific provider.
4. **No personal data fields.** Neither schema has name, email, phone, address, or account ID fields. Both schemas set `additionalProperties` to `false`, so adding such a field fails validation. Fixtures must also set `contains_personal_data` to `false`.
5. **`pain_point_label` is nullable.** It stays `null` until the taxonomy from issue #8 exists.
6. **Fixture content.** The `question` text in `syn-001` and `syn-009` is copied from `examples/ownership-code/synthetic-scenarios.json` (version 0.1.0). The `expected_risk_flags` and `reviewer_notes` values are added by these fixtures and are not in that file.
7. **The example result is not a real run.** It uses `mock` as the provider, and its scores, reviewer time, and token and cost numbers are invented to show the format.

## Validate

Install the validator once:

```
pip install check-jsonschema
```

From this directory, run:

```
check-jsonschema --schemafile input-fixture.schema.json ../fixtures/syn-001.json ../fixtures/syn-009.json
check-jsonschema --schemafile evaluation-result.schema.json ../examples/syn-001-result.json
check-jsonschema --check-metaschema input-fixture.schema.json evaluation-result.schema.json
```

Each command prints `ok -- validation done` when the files are valid. An invalid file prints the path of the failing field and the reason, for example `'abc' is not one of ['synthetic', 'public', 'partner-approved']`.

The `jsonschema` package's own command line (`python3 -m jsonschema`) also works, but it is deprecated upstream and prints a warning, so this README uses `check-jsonschema`.

## Not covered here

- How to resolve two reviewers who score the same draft differently. The example result lists this under `limitations`.
- Source card format. It depends on source cards existing in the repository.
- Pain-point labels. They depend on issue #8.
