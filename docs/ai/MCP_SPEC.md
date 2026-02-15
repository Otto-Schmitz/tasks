# MCP Integration

MCP (Model Context Protocol) permite que agents interajam com Tasks.

## Endpoints MCP

GET /mcp/tasks/pull
POST /mcp/tasks/{id}/result
POST /mcp/tasks/{id}/heartbeat

## Payload padrão

{
  taskId,
  goal,
  repoContext,
  constraints,
  priority
}
