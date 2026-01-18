# 🤖 MARCUS MCP - AI-Powered n8n Automation System

**Production-Ready Deployment** | Stand: 2026-01-18

MARCUS (Multi-Agent Reasoning & Coordination Universal System) ist ein intelligentes MCP-Server-System für n8n Workflow-Automation mit KI-Integration.

## 🌟 Highlights

- ✅ **Smart Model Router** - Automatische Auswahl aus 15+ kostenlosen AI Models (2026)
- ✅ **Auto-Category Detection** - Erkennt CODING/CREATIVE/REASONING/GENERAL automatisch
- ✅ **20+ MCP Tools** - n8n Workflows, Optigem CRM, AI Agents
- ✅ **Intelligent Fallback** - Automatischer Model-Wechsel bei Rate Limits
- ✅ **CLI Interface** - `marcus` Command für Admins
- ✅ **Production-Ready** - Docker Compose, Health Checks, Monitoring

## 🏗️ Architektur

\`\`\`
┌─────────────────────────────────────────────────────────────┐
│                      MARCUS Ecosystem                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   n8n 2.2    │◄───│  MARCUS MCP  │───►│  PostgreSQL  │  │
│  │  Port 5678   │    │  Port 3000   │    │  + pgvector  │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│         ▲                    ▲                              │
│         │                    │                              │
│         ▼                    ▼                              │
│  ┌──────────────┐    ┌──────────────┐                      │
│  │    Redis     │    │Smart Router  │                      │
│  │  Queue Mode  │    │15+ AI Models │                      │
│  └──────────────┘    └──────────────┘                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
\`\`\`

## 🚀 Quick Start

### Installation

\`\`\`bash
# 1. Clone Repository
git clone https://github.com/sschuerg/marcus-infrastructure
cd marcus-infrastructure

# 2. Setup Secrets
cp .env.example .env
# Editiere .env und füge API Keys hinzu

# 3. Start System
docker compose up -d

# 4. Health Check
curl http://localhost:3000/health
\`\`\`

### CLI Usage

\`\`\`bash
# System Status
marcus status

# Liste alle n8n Workflows
marcus liste workflows

# Suche Workflows
marcus suche workflow Agent

# Analysiere Workflow mit AI
marcus analysiere workflow <WORKFLOW_ID>

# Synchronisiere Credentials
marcus sync

# Frage an General AI Assistant
marcus "Wie erstelle ich einen REST API Workflow?"
\`\`\`

## 🎯 Smart Model Router

Das Herzstück von MARCUS - wählt automatisch das beste kostenlose AI Model basierend auf deiner Anfrage.

### Supported Categories

| Category | Models | Use Cases |
|----------|--------|-----------|
| **CODING** | Qwen 2.5 Coder 32B, DeepSeek Coder | Code-Generierung, Debugging, Refactoring |
| **CREATIVE** | Llama 3.3 70B, Hermes 3, Gemini Flash | Texte, Gedichte, Storytelling |
| **REASONING** | Gemini 2.0 Flash, Llama 3.3 | Problemlösung, Analyse, Planung |
| **GENERAL** | Gemini 2.0 Flash, Phi-3, Llama 3.3 | Allgemeine Fragen, Dokumentation |

### Auto-Detection

Der Router erkennt automatisch die Kategorie anhand von Keywords:

\`\`\`javascript
"Write a Python function" → CODING → Qwen Coder
"Write a poem about AI" → CREATIVE → Llama 3.3 70B
"Analyze this problem" → REASONING → Gemini 2.0
\`\`\`

## 🔧 MCP Tools (20+)

### n8n Workflow Management
- \`list_workflows\` - Alle Workflows auflisten
- \`get_workflow\` - Workflow-Details abrufen
- \`create_workflow\` - Neuen Workflow erstellen
- \`activate_workflow\` - Workflow aktivieren/deaktivieren
- \`execute_workflow\` - Workflow manuell ausführen
- \`search_n8n_knowledge\` - Workflows durchsuchen

### n8n Node System
- \`list_node_types\` - Verfügbare Node-Typen
- \`get_node_template\` - Node-Template abrufen
- \`search_node_types\` - Nodes suchen
- \`generate_workflow_from_template\` - Workflow aus Template generieren
- \`import_workflow\` - Workflow importieren & reparieren

### AI Assistants
- \`analyze_workflow_with_ai\` - Workflow mit Qwen Coder analysieren
- \`consult_ai_general\` - Allgemeiner AI Assistant (Smart Router)

### Optigem CRM
- \`query_optigem_persons\` - Personen suchen
- \`query_optigem_person_by_id\` - Person per ID abrufen

### System Tools
- \`list_credentials\` - n8n Credentials auflisten
- \`sync_n8n_credentials\` - Secrets zu n8n synchronisieren
- \`deploy_mcp_agent\` - AI Agent als n8n Workflow deployen
- \`get_error_incidents\` - Sherlock Error Tracking

## 📁 Projekt-Struktur

\`\`\`
marcus-infrastructure/
├── docker-compose.yml          # Container-Orchestrierung
├── .env.example                # Environment Template
├── README.md                   # Diese Datei
├── docs/
│   ├── DEPLOYMENT_GUIDE.md     # Deployment-Anleitung
│   ├── API.md                  # API-Dokumentation
│   ├── CLI.md                  # CLI Guide
│   └── TROUBLESHOOTING.md      # Problemlösungen
└── workflows/                  # n8n Workflow Exports

marcus-mcp/
├── src/
│   ├── services/
│   │   ├── smartModelRouter.ts    # AI Model Router
│   │   └── openRouterService.ts   # OpenRouter Integration
│   ├── tools/                     # 20+ MCP Tools
│   └── index.ts                   # MCP Server Entry
└── package.json
\`\`\`

## 🔐 Environment Variables

\`\`\`bash
# n8n Configuration
N8N_API_KEY=eyJhbGc...
N8N_BASE_URL=http://marcus-n8n:5678

# Database
POSTGRES_PASSWORD=MarcusProduction2026!

# MCP Server
MCP_BEARER_TOKEN=DMG!2

# AI Models
OPENROUTER_API_KEY=sk-or-v1-...
\`\`\`

## 🎨 AI-Powered Workflows

MARCUS kommt mit 5 vorkonfigurierten AI-Workflows:

1. **MCP-Agent-General-Assistant** - Allgemeiner AI-Assistent
2. **MCP-Agent-Troubleshooter** - n8n Execution Debugger
3. **MCP-Agent-Workflow-Analyzer** - Workflow-Analyse
4. **MCP-Tool-N8n-Search** - Workflow-Suche
5. **MCP-Tool-Optigem-Query** - CRM-Datenbankabfragen

## 📊 Monitoring

\`\`\`bash
# Container Status
docker compose ps

# MCP Logs
docker logs marcus-mcp --tail 50

# Model Usage
docker logs marcus-mcp | grep "Selected model"
\`\`\`

## 🚀 Production Ready

- ✅ Docker Compose Deployment
- ✅ Health Checks & Monitoring
- ✅ Bearer Token Security
- ✅ Auto-Restart on Failure
- ✅ Smart AI Model Rotation

## 📚 Dokumentation

- [API Documentation](docs/API.md)
- [CLI Guide](docs/CLI.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)

## 👤 Maintainer

**Steffen Schürg**  
INRI Management Consulting GmbH  
n8n Solutions Architect

---

**Built with ❤️ using n8n, TypeScript, Docker & OpenRouter**

*Last updated: 2026-01-18*
