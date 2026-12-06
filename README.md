# Somalix™ Public Reproducible Benchmarks

Ce dépôt public autonome permet à n'importe quel ingénieur ou site de classement de reproduire et auditer les scores **Somalix™ Closed-Loop** (`pass@1` vs boucle fermée compilation/tests) sans dépendre d'aucun composant interne privé.

## Résultats Récents (`bmk-59a2f343`)

- **Score One-Shot (`pass@1`)**: `20%`
- **Score Somalix™ Closed-Loop**: **`100%`** (`+80%`)
- **Empreinte SHA-256**: `b194bf57406a3f487830554528c50052e27f923790985c7370b72ceb82a2e254`

> *Note : Ce score de 100% provient de notre suite de test interne (Built-in Verification Suite sur échantillon de 5 tâches), tandis que les résultats officiels sur les 542 tâches complètes EvalPlus figurent dans les tableaux ci-dessous.*

### 🏆 Comparatif d'Efficacité : One-Shot vs Somalix™ Closed-Loop (542 Tâches)

| Modèle / Architecture | Taille / Passerelle | HumanEval+ (`pass@1`) | MBPP+ (`pass@1`) | Somalix Closed-Loop (542 tâches) | Latence Moyenne |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ministral (Base One-Shot) | 3B (`ministral-3:3b`) | 72.0% | 56.1% | N/A | ~150 ms |
| **Somalix™ Sovereign API + Closed-Loop** | **Montréal API (`northamerica-northeast1`)** | **93.3%** *(97.0% base)* | **86.5%** *(98.9% base)* | **93.3% HE+ / 86.5% MBPP+** | **< 500 ms** |
| Modèles concurrents 7B/13B | 7B - 13B | ~65-75% | ~50-60% | Variable | 1.5s - 3s |

*Voir le détail complet des exécutions certifiées dans [BENCHMARK_SCORECARD.md](./BENCHMARK_SCORECARD.md) et [latest-benchmark-report.json](./latest-benchmark-report.json).*

### 📊 Résultats Officiels Certifiés (542 Tâches EvalPlus)

| Benchmark Suite | Total Tasks | `ministral-3:3b` One-Shot (Base / Plus) | Somalix™ Closed-Loop (Base / Plus) | État / Exécution |
| :--- | :---: | :---: | :---: | :---: |
| **HumanEval+** | 164 | **76.2%** / **72.0%** | **97.0%** / **93.3%** *(+21.3 pts)* | [Voir les .jsonl](evalplus_results/humaneval/) |
| **MBPP+** | 378 | **68.3%** / **56.1%** | **98.9%** / **86.5%** *(+30.4 pts)* | [Voir les .jsonl](evalplus_results/mbpp/) |

> *Note méthodologique : Ligne One-Shot évaluée en mode greedy (`temperature=0.0`) via `evalplus.evaluate` sur `ministral-3:3b`. Ligne Somalix™ Closed-Loop évaluée via `https://cogninet.ca/api/somalix/v1` (passerelle souveraine Montréal `northamerica-northeast1` + boucle fermée compilation/tests locaux `max_retries=2`), puis certifiée sur les 542 tâches par `evalplus.evaluate` officiel. Détails dans [BENCHMARK_SCORECARD.md](./BENCHMARK_SCORECARD.md).*
---

## Démarrage Rapide Plug & Play (1 Commande)

### Option A — Via Node.js 22+ sur votre endpoint OpenAI-compatible (ou Ollama local)
```bash
export OPENAI_BASE_URL="https://cogninet.ca/api/somalix/v1"
export OPENAI_API_KEY="VOTRE_JETON_TEMPORAIRE_30J"
export SOMALIX_MODEL="ministral-3:3b"
node runner/eval_openai_harness.mjs --dataset datasets/humaneval_sample.jsonl --max-retries 2
```

### Option B — Via Docker isolé (reproductibilité 100 % hermétique)
```bash
docker build -t somalix-bench .
docker run --rm \
  -e OPENAI_BASE_URL="https://cogninet.ca/api/somalix/v1" \
  -e OPENAI_API_KEY="VOTRE_JETON_TEMPORAIRE_30J" \
  -e SOMALIX_MODEL="ministral-3:3b" \
  somalix-bench
```

### Option C — Soumission officielle EvalPlus (HumanEval+ / MBPP+)
```bash
export SOMALIX_API_KEY="VOTRE_JETON_TEMPORAIRE_30J"
bash evalplus-submit.sh
```

---

## Vérification de l'API Publique OpenAI-Compatible
```bash
export SOMALIX_API_KEY="VOTRE_JETON_TEMPORAIRE_30J"
bash verify-openai-endpoint.sh
```
