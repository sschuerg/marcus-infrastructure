# Troubleshooting Guide

## Container Issues

### Container startet nicht
\`\`\`bash
docker compose down
docker compose build --no-cache marcus-mcp
docker compose up -d
docker logs marcus-mcp
\`\`\`

### Container crashed
\`\`\`bash
docker logs marcus-mcp --tail 100
# Prüfe auf ES Module Errors, Port Conflicts
\`\`\`

## AI Model Errors

### Rate Limit Error (429)
**Symptom:** "Provider returned error 429"

**Lösung:** Der Smart Router wechselt automatisch. Warte 1-2 Minuten.

### All models failed
\`\`\`bash
# Prüfe OpenRouter API Key
grep OPENROUTER ~/.secrets.env

# Check logs
docker logs marcus-mcp | grep "model-router"
\`\`\`

## CLI Issues

### Command not found
\`\`\`bash
# Prüfe Installation
ls -la ~/.local/bin/marcus

# Fix permissions
chmod +x ~/.local/bin/marcus

# Add to PATH wenn nötig
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
\`\`\`

### Connection refused
\`\`\`bash
# Prüfe ob MCP Server läuft
docker compose ps marcus-mcp

# Restart
docker compose restart marcus-mcp
\`\`\`

## n8n Connection Issues

### ECONNREFUSED
\`\`\`bash
# Prüfe n8n Container
docker compose ps marcus-n8n

# Check network
docker network inspect marcus-infrastructure_marcus-net

# Restart n8n
docker compose restart marcus-n8n
\`\`\`

### API Key Invalid
\`\`\`bash
# Regenerate n8n API Key
# Gehe zu n8n UI → Settings → API → Create New Key

# Update .env
nano ~/.secrets.env
# N8N_API_KEY=new-key-here

# Restart MCP
docker compose restart marcus-mcp
\`\`\`

## Database Issues

### Connection Error
\`\`\`bash
docker compose ps marcus-db
docker logs marcus-db --tail 50
\`\`\`

### Reset Database
\`\`\`bash
docker compose down
docker volume rm marcus-infrastructure_postgres_data
docker compose up -d
\`\`\`

## Performance Issues

### Slow AI Responses
- Manche Models sind langsamer (Llama 3.3 70B)
- Der Router rotiert automatisch zu schnelleren Models
- Timeout nach 45 Sekunden

### High Memory Usage
\`\`\`bash
docker stats marcus-mcp
# Normal: ~200-500MB
\`\`\`

## Getting Help

\`\`\`bash
# System Status
marcus status

# Container Logs
docker compose logs --tail=100

# Test Health
curl http://localhost:3000/health
\`\`\`
