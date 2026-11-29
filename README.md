# Vu Tran — Technology Portfolio

Portfolio site for projects and field notes across cybersecurity, network and systems administration, cloud infrastructure, and applied AI.

- **Portfolio:** [vusi.is-a.dev](https://vusi.is-a.dev)
- **Featured case study:** [Municipal SOC Triage](municipal-soc-triage.html)
- **Released capstone:** [industry-synthesis-project · v1.0-submission](https://github.com/vutran-us/industry-synthesis-project/tree/v1.0-submission)

## Featured project

### Human-controlled municipal SOC triage prototype

An academic capstone prototype that validates network-flow batches, halts when configured drift checks fail, scores flows with a Random Forest, drafts review tickets through a bounded LLM agent, checks drafts against evidence, and requires analyst approval.

On the UNSW-NB15 benchmark test split, the Random Forest achieved **96.80% recall and 82.40% precision at threshold 0.65**. A combined model-or-service-flag vote added 3,047 false positives without additional detections, so it was rejected as the default.

These are prototype benchmark findings, not production performance claims. The project was not deployed in a municipal SOC; the dataset, drift settings, and small live-drafting sample limit what can be inferred. Human review is mandatory, and the ticket checker has a documented false negative. The [case study](municipal-soc-triage.html) covers architecture, security boundaries, results, and limitations.

## Repository contents

- `index.html` — responsive portfolio home page
- `municipal-soc-triage.html` — detailed project case study
- `CNAME` — custom domain for GitHub Pages
