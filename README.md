# Somalix™ Public Reproducible Benchmarks

Ce dépôt public autonome permet à n'importe quel ingénieur ou site de classement de reproduire et auditer les scores **Somalix™ Closed-Loop** (`pass@1` vs boucle fermée compilation/tests) sans dépendre d'aucun composant interne privé.

## Résultats Récents (`bmk-60ca952e`)

- **Score One-Shot (`pass@1`)**: `6.7%`
- **Score Somalix™ Closed-Loop**: **`33.3%`** (`+26.6%`)
- **Empreinte SHA-256**: `ed173fa0262c2ebc1bffe36e6b7e37476af29a91192771104ec1f911c29843cc`

Voir le détail complet dans [BENCHMARK_SCORECARD.md](./BENCHMARK_SCORECARD.md) et [latest-benchmark-report.json](./latest-benchmark-report.json).

---

## Démarrage Rapide Plug & Play (1 Commande)

### Option A — Via Node.js 22+ sur votre endpoint OpenAI-compatible (ou Ollama local)
```bash
export OPENAI_BASE_URL="https://cogninet.ca/api/somalix/v1"
export OPENAI_API_KEY="VOTRE_JETON_TEMPORAIRE_30J"
export SOMALIX_MODEL="somalix-local-7b"
node runner/eval_openai_harness.mjs --dataset datasets/humaneval_sample.jsonl --max-retries 2
```

### Option B — Via Docker isolé (reproductibilité 100 % hermétique)
```bash
docker build -t somalix-bench .
docker run --rm \
  -e OPENAI_BASE_URL="https://cogninet.ca/api/somalix/v1" \
  -e OPENAI_API_KEY="VOTRE_JETON_TEMPORAIRE_30J" \
  -e SOMALIX_MODEL="somalix-local-7b" \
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
