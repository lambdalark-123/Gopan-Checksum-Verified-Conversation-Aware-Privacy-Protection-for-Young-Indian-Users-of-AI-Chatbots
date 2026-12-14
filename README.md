# Gopan

Local, explainable PII protection for Indian students' prompts to AI chatbots.
Detects Aadhaar (Verhoeff), PAN, phone (incl. spaced, words, Devanagari digits), UPI, cards (Luhn + issuer),
bank a/c, IFSC, vehicle, DOB, email, plus youth-context items: names, school/college, student/roll IDs, addresses.
Masks with consistent placeholders, restores locally, gives a risk level and plain-language reasons.

    from gopan import Gopan
    safe, session, report = Gopan().sanitize("I am Rahul, call 98765 43210")
    print(safe, report.level)        # I am [NAME_1], call [PHONE_1]  HIGH
    print(session.restore("Hi [NAME_1]"))

## Reproduce
    python benchmark/generate.py     # GopanBench v0 (2,000 synthetic prompts, seed 7)
    python benchmark/evaluate.py     # all systems
    python benchmark/report.py       # table + chart in results/
    pytest -q tests

## Evaluation protocol (read before editing code)
* `benchmark/pgbench_v0.jsonl` - 2,000 synthetic prompts: development set, used for tuning.
* `benchmark/pgchallenge_v1.jsonl` - 100 hand-written prompts, FROZEN before the NER layer was built (see `CHALLENGE_SHA256.txt`).
  Evaluated once for the reported numbers. Do not tune on it. Add new prompts as a NEW file (v2), never edit v1.
* `python benchmark/eval2.py synthetic|challenge` writes tables with 95% cluster-bootstrap CIs and paired ablations to `results/`.

## Status
v0.4: rules + local NER + optional neural backend (CobuildX) + checksum veto + evidence gating + conversation linkage risk. See CHANGELOG.md for what is and is not blind-evaluated.
hand-written challenge set, ablations, paper.  All benchmark data is synthetic; no real person's data is used.
