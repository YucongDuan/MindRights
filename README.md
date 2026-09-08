# MindRights - 认知正当程序与真价值罗盘

Created by Yucong Duan (段玉聪).

When AI access is restricted, demand a reason, a limit, an appeal, and a lawful alternative.  
当AI访问被限制：要求依据、范围、期限、申诉和合法替代。

MindRights is a privacy-first, offline-capable open-source module for individuals facing AI capability tiers, account restrictions, content controls, anthropomorphic persuasion, or automated decisions.

It does not bypass geofencing, identity verification, account controls, sanctions, mandatory labels, or safety systems. It creates:

- a machine-readable Restriction Receipt;
- a cognitive due-process audit;
- a neutral appeal and human-review request;
- lawful local/human/lower-risk alternatives;
- a cognitive-manipulation audit;
- a personal Cognitive Charter;
- a non-monetary True Value Compass;
- append-only evidence receipts;
- a versioned cross-jurisdiction policy seed.

## Why this is different

Money is treated as a resource, not the final value. Options must first pass truth, dignity, autonomy, and serious-harm gates. Then the system compares learning, care, creation, reciprocity, community, stewardship, and future options. No aggregate moral or human-worth score exists.

## Quick start

```bash
python mindrights.py restriction-audit examples/restriction-example.json
python mindrights.py appeal examples/restriction-example.json --lang zh
python mindrights.py compare-values examples/value-options.json
python mindrights.py manipulation-audit examples/manipulation-example.json
python mindrights.py charter --out my-cognitive-charter.json
```

Open `docs/index.html` for the browser app. It uses local storage and has no telemetry.

## Publish without a 364th repository

Use `integration/install_into_afteranswer.py` to add the module under an existing AfterAnswer repository. The script never pushes or creates a repository.

## Legal and safety boundary

MindRights provides structured information and evidence tools, not legal advice. It does not determine that a restriction is lawful or unlawful and does not enable circumvention.
