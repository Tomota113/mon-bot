# mon-bot

## Rôle
Bot de poker pour l'arène i151 (moteur, suivi des cartes, évaluation, benchmarks).

## Stack
Python, i151-arena-sdk.

## Lancer
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python benchmark_suite.py
```

## Tester
```bash
.venv/bin/python test_engine.py && .venv/bin/python test_m1_adversarial.py && .venv/bin/python test_symmetric_stress.py
```
