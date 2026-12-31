# env_drift

Which environments have drifted from what was declared.

A fleet of dev, QA and staging environments drifts the moment nobody is watching: an image
pinned a year ago, a staging box with a database port open to the world, a backup policy that
was never applied, a GPU environment left running after the experiment. Each one is invisible
until it is either a bill or an incident.

## Run it

```bash
python3 env_drift.py fleet.json
python3 env_drift.py --selftest
```

Input shape:

```json
{"policy": {"max_age_days": 180},
 "environments": [{"name": "staging-web",
                   "declared": {"image": "web:2026.11", "cpu": 4, "memory_gb": 8,
                                "backup": "weekly", "patch_level": "2026-11"},
                   "observed": {"image": "web:2026.08", "open_ports": [443, 5432],
                                "age_days": 240, "cpu_percent": 31}}]}
```

## What it flags

- any declared field the running environment disagrees with, named with both values
- a field that was never declared, which is drift waiting to happen
- no backup policy at all
- a database, cache or remote access port open to the internet
- an environment past the rebuild point, so it is running an image nobody chose recently
- a GPU held with no justification recorded
- an environment averaging almost no CPU for a month, which is an idle server on the bill

## Limits

It compares two descriptions, not the machine: it cannot see a package installed by hand or a
firewall rule changed in a console. Run it on a schedule against the same source of truth the
console reads, and it catches the drift that starts as a one-off fix.

Python 3 standard library only.

Deepak Adhikari - https://deepak-ai369.github.io
