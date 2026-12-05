# Method

This page explains how Trace links items, how it scores risks and which gaps it reports, so you can judge whether it fits your process.

Trace is a planning and review tool. It is not a validated QMS system (see the README).

## Data model

| Item | Links to | Typical source in regulated work |
| --- | --- | --- |
| User need | – | Intended use, user requirements (IEC 62366-1 use specification) |
| Requirement | One parent user need; tested by tests | System or software requirements (IEC 62304 §5.2, ISO 26262 Part 6) |
| Risk | Controlled by requirements | Hazard → harm analysis (ISO 14971 §5–7) |
| Test | Verifies requirements; result pass, fail or not run | Verification records (IEC 62304 §5.7, design verification) |

Renaming an ID updates every reference to it.

## Risk level

Each risk has a severity and a probability from 1 to 5. The level is severity × probability:

| Level | Shown as |
| --- | --- |
| 12–25 | High |
| 6–11 | Medium |
| 1–5 | Low |

These bands are a common default. ISO 14971 asks each manufacturer to define its own risk acceptability criteria, so adjust your interpretation to your risk management plan.

## Gap checks

| Check | Reported when |
| --- | --- |
| Requirements without a test | No test lists the requirement |
| Requirements with failing tests | At least one linked test has the result "fail" |
| Risks without a control | No requirement is listed as a control |
| Risk controls not yet verified | A control exists, but not all of its tests pass (ISO 14971 §7.2) |
| User needs without requirements | No requirement has the need as its parent |
| Requirements without a user need | The requirement has no parent need |
| Tests that verify nothing | The test links to no existing requirement |
| Broken links | An ID is referenced but not defined |

Coverage on the overview is the share of requirements that have at least one test.

## Hazard library

The 26 hazards are grouped in seven areas following the hazard categories of ISO 14971 Annex C (energy, biological and chemical, function and performance, information and software, use error, environment) plus a group for AI and machine learning. Each comes with a suggested starting severity and probability that you should replace with your own assessment.

## Templates

The four project templates (wearable ECG app, infusion pump, rapid troponin test, electric power steering ECU) are illustrative examples, not complete or reviewed design files.

## References

- ISO 14971:2019 Medical devices – Application of risk management to medical devices
- IEC 62304:2006 + A1:2015 Medical device software – Software life cycle processes
- IEC 62366-1:2015 + A1:2020 Medical devices – Application of usability engineering
- ISO 26262:2018 Road vehicles – Functional safety

Found an error? Please [open an issue](https://github.com/harishindl/trace-matrix/issues).
