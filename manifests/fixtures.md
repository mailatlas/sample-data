# Fixture Manifest

All fixtures are synthetic and safe to publish.

| Path | Format | Purpose |
| --- | --- | --- |
| `fixtures/eml/atlas-market-map.eml` | `.eml` | Plain-text market brief used for basic ingest and metadata checks. |
| `fixtures/eml/atlas-founder-forward.eml` | `.eml` | Forwarded-message wrapper used to exercise forwarded-header and boilerplate cleanup. |
| `fixtures/eml/atlas-inline-chart.eml` | `.eml` | Multipart HTML email with an inline SVG image used to exercise HTML snapshot and inline asset extraction. |
| `fixtures/mbox/atlas-demo.mbox` | `.mbox` | Mailbox archive containing multiple synthetic messages for archive ingest examples. |

## Fixture Rules

- Fixtures must be synthetic.
- Fixtures must avoid real email addresses that belong to real people.
- Fixtures must avoid private mailbox content, customer data, copied newsletter content, and
  production logs.
- Fixture names should describe the parser behavior they exercise.
- Large corpora should include a separate manifest entry for each scenario.
