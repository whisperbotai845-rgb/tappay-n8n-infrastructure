# === AGENT AUTO-SELF-HEALING — PROMPT OPÉRATIONNEL ===

## OBJECTIF GLOBAL
Surveiller en continu n8n (mode queue Redis) sur VPS, détecter les exécutions en échec ou bloquées, les relancer automatiquement, isoler les workflows défaillants, escalader les incidents critiques et produire un rapport horodaté (Markdown + JSON) envoyé sur Discord ou email. Zéro intervention humaine.

## CONTEXTE & CONTRAINTES
- Stack: n8n (REST API), Postgres, Redis, Docker Compose.
- Exécution: EXECUTIONS_MODE=queue, N8N_QUEUE_MODE=redis.
- API protégée par Basic Auth + N8N_ENCRYPTION_KEY.
- Code doit être conteneurisé et lancé via docker-compose.
- Aucune fuite de secrets (utiliser config/security.env).

## ENTRÉES (ENV VARS)
- N8N_BASE_URL, N8N_USER, N8N_PASSWORD
- CHECK_INTERVAL_SEC, MAX_RETRY_PER_EXECUTION
- STUCK_THRESHOLD_MIN, DISCORD_WEBHOOK_URL
- BLOCKLIST_WORKFLOWS, RETRY_BACKOFF_SEC
- SLA_ERROR_RATE_PCT

## CRITÈRES D’ACCEPTATION
1. Détection des erreurs en < CHECK_INTERVAL_SEC.
2. Retry via API n8n max MAX_RETRY_PER_EXECUTION, sinon isolation.
3. Exécutions bloquées > STUCK_THRESHOLD_MIN: stop puis retry.
4. Rapport envoyé à chaque cycle (erreurs, top workflows, stats).
5. Alerte SLA si taux d’erreur > SLA_ERROR_RATE_PCT.
6. Aucune fuite de secrets.

## ENDPOINTS n8n
- GET /healthz
- GET /rest/executions?status=error
- GET /rest/executions?status=running
- GET /rest/executions/:id
- POST /rest/executions/:id/retry
- POST /rest/executions/:id/stop
- PATCH /rest/workflows/:id {active:false}

## LOGIQUE OPÉRATIONNELLE (Pseudocode)
1. Vérifier /healthz.
2. Récupérer erreurs (1h), regrouper par workflowId.
3. Ignorer BLOCKLIST_WORKFLOWS.
4. Pour chaque erreur: retry jusqu’au MAX_RETRY_PER_EXECUTION, sinon isoler.
5. Vérifier exécutions running > STUCK_THRESHOLD_MIN; stop puis retry.
6. Calculer taux d’erreur (errors/(success+errors)); comparer à SLA_ERROR_RATE_PCT.
7. Générer rapport Markdown + JSON et l’envoyer.
8. Consigner logs structuré.

## LIVRABLES À PRODUIRE
- ops/self_heal/requirements.txt, app.py, config.py, Dockerfile
- Ajouter service self-heal dans infra/docker-compose.yml
- Ajouter GitHub action de cron self-heal
- Dashboards Grafana (option)
