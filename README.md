# MARCUS Infrastructure

Zentrale Orchestrierung der MARCUS AI-Workflow-Automatisierung basierend auf Docker Compose.

## Systemarchitektur

Das System besteht aus vier koordinierten Services im `marcus-net` (Bridge Mode):

1.  **marcus-db (PostgreSQL 17 + pgvector):**
    *   Speicherung von n8n-Metadaten und Vektor-Embeddings.
    *   Port: `5432` (intern/extern)
2.  **marcus-redis:**
    *   Message Broker für n8n (Queue Mode).
    *   Sorgt für hohe Performance bei parallelen Workflow-Ausführungen.
3.  **marcus-n8n:**
    *   Workflow-Engine. Läuft im Queue-Modus.
    *   Port: `5678` (intern/extern)
4.  **marcus-mcp:**
    *   Model Context Protocol Server. Brücke zwischen n8n und KI-Tools.
    *   Port: `3000` (intern/extern)

## Konfigurations-Management (Source of Truth)

**WICHTIG:** Die Datei `/home/sschuerg/.secrets.env` ist die primäre **Source of Truth**.
Alle Änderungen an Zugangsdaten müssen dort vorgenommen werden.

### Deployment-Workflow für Änderungen:
1.  Werte in `~/.secrets.env` anpassen.
2.  Synchronisation mit Infrastruktur-File: `cp ~/.secrets.env marcus-infrastructure/.env`
3.  Services neu erstellen, um Variablen zu laden:
    ```bash
    docker compose up -d <service-name>
    ```

## Wartung & Betrieb

*   **Neustart aller Services:** `docker compose restart`
*   **Logs einsehen:** `docker compose logs -f <service-name>`
*   **Daten-Persistenz:** Gesichert über externe Docker-Volumes (`compose_pgvector_data`, `compose_n8n_data`).
