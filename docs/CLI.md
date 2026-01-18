# MARCUS CLI - Command Line Interface

## Installation

Das CLI ist automatisch unter \`~/.local/bin/marcus\` verfügbar.

## Befehle

### System Status
\`\`\`bash
marcus status
\`\`\`

### Workflows
\`\`\`bash
# Liste alle
marcus liste workflows

# Suche
marcus suche workflow MCP

# Analysiere
marcus analysiere workflow g87tWsC1WCq12DAK
\`\`\`

### Credentials
\`\`\`bash
marcus sync
\`\`\`

### AI Assistant
\`\`\`bash
marcus "Wie erstelle ich einen Workflow?"
marcus "Write a Python function"
\`\`\`

## Beispiele

\`\`\`bash
# Quick Health Check
marcus status

# Finde alle Agent-Workflows
marcus suche workflow Agent

# Lass AI einen Workflow analysieren
marcus analysiere workflow g87tWsC1WCq12DAK

# Code-Frage (nutzt automatisch CODING Model)
marcus "How do I create a REST API in TypeScript?"

# Creative-Frage (nutzt CREATIVE Model)
marcus "Write a haiku about automation"
\`\`\`

## Category Auto-Detection

Das CLI erkennt automatisch die beste AI-Kategorie:

| Keywords | Category | Model |
|----------|----------|-------|
| code, function, debug, api | CODING | Qwen Coder |
| write, poem, story, creative | CREATIVE | Llama 3.3 70B |
| analyze, solve, problem | REASONING | Gemini Flash |
| Sonstige | GENERAL | Gemini Flash |
