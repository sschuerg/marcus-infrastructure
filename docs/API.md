# MARCUS MCP - API Documentation

## Base URL
\`\`\`
http://localhost:3000
\`\`\`

## Authentication
\`\`\`bash
Authorization: Bearer DMG!2
\`\`\`

## Endpoints

### Health Check
\`\`\`http
GET /health
\`\`\`

**Response:**
\`\`\`json
{
  "status": "ok",
  "server": "MARCUS",
  "version": "1.0.0"
}
\`\`\`

### Execute Tool
\`\`\`http
POST /webhook
Content-Type: application/json
Authorization: Bearer DMG!2
\`\`\`

**Request:**
\`\`\`json
{
  "tool": "list_workflows",
  "args": {}
}
\`\`\`

## Tools Reference

### Workflow Tools

#### list_workflows
\`\`\`json
{"tool": "list_workflows", "args": {}}
\`\`\`

#### get_workflow
\`\`\`json
{"tool": "get_workflow", "args": {"workflowId": "ABC123"}}
\`\`\`

#### create_workflow
\`\`\`json
{
  "tool": "create_workflow",
  "args": {
    "name": "My Workflow",
    "nodes": [...],
    "connections": {...}
  }
}
\`\`\`

### AI Tools

#### consult_ai_general
\`\`\`json
{
  "tool": "consult_ai_general",
  "args": {
    "prompt": "Your question here"
  }
}
\`\`\`

#### analyze_workflow_with_ai
\`\`\`json
{
  "tool": "analyze_workflow_with_ai",
  "args": {
    "workflowId": "ABC123"
  }
}
\`\`\`

### CRM Tools

#### query_optigem_persons
\`\`\`json
{
  "tool": "query_optigem_persons",
  "args": {
    "searchTerm": "Müller"
  }
}
\`\`\`

## Smart Model Router

Der AI Assistant nutzt automatisch verschiedene Models basierend auf der Anfrage:

- **CODING**: Qwen 2.5 Coder, DeepSeek Coder
- **CREATIVE**: Llama 3.3 70B, Hermes 3
- **REASONING**: Gemini 2.0 Flash
- **GENERAL**: Gemini 2.0 Flash, Phi-3

## Error Handling

\`\`\`json
{
  "error": "Tool 'xyz' not found",
  "stack": "..."
}
\`\`\`
