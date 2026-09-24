# What stays in the service

The line is drawn at the numbers.

**Public (this repository):** the readers — robots policy, crawler identification and forgery verification, the quotable reading, image signals, the markdown-negotiation and agent-surface probes, the JSON-LD graph, and the three-state row contract. Anyone can run them on any page and get the same reading the scanner gets.

**Private (crawlcheck.io):** the scoring — the threshold each reading is judged against, the weight each section carries in the grade, and the corpus calibration those numbers were set from — plus fetching a site as fifteen crawler identities, the record over time, monitoring, the dataset, and billing.

Since 0.5.0 the boundary is enforced by a test: the package must export the reading and not the scoring, and the source is checked for the calibration figures it used to carry.

Why publish the readers at all: a measurement you cannot reproduce is an opinion. The grade is the product; the facts it is built from belong to the site owner.

Roadmap: the machine-file readers (`llms.txt`, entity map, the soft-404 and challenge verdicts behind them), each shipping only with a parity test against the live service.
