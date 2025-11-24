# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-ops-efficiency.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-ops-efficiency.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-ops-efficiency.state.mcp.create` - Criação de novo MCP
- `mcp-ops-efficiency.state.mcp.update` - Atualização de MCP existente
- `mcp-ops-efficiency.state.mcp.delete` - Exclusão de MCP
- `mcp-ops-efficiency.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-ops-efficiency.state.events.>` - Todos os eventos de estado
- `mcp-ops-efficiency.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-ops-efficiency.state.events.template` - Eventos relacionados a templates
- `mcp-ops-efficiency.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-ops-efficiency.state.cache.invalidate` - Invalidação de cache
- `mcp-ops-efficiency.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-ops-efficiency.mcp.generate` - Geração de projeto MCP
- `mcp-ops-efficiency.mcp.validate` - Validação de projeto MCP
- `mcp-ops-efficiency.mcp.deploy` - Deploy de projeto MCP
- `mcp-ops-efficiency.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-ops-efficiency.mcp.handlers.>` - Todos os handlers MCP
- `mcp-ops-efficiency.mcp.handlers.tools` - Handlers de tools
- `mcp-ops-efficiency.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-ops-efficiency.ai.chat` - Requisições de chat
- `mcp-ops-efficiency.ai.rag` - Operações de RAG
- `mcp-ops-efficiency.ai.memory` - Operações de memória
- `mcp-ops-efficiency.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-ops-efficiency.ai.models.>` - Operações com modelos
- `mcp-ops-efficiency.ai.models.load` - Carregamento de modelo
- `mcp-ops-efficiency.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-ops-efficiency.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-ops-efficiency.infrastructure.storage.>` - Operações de storage
- `mcp-ops-efficiency.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-ops-efficiency.services.orchestration.>` - Operações de orquestração
- `mcp-ops-efficiency.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-ops-efficiency.monitoring.metrics.>` - Publicação de métricas
- `mcp-ops-efficiency.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-ops-efficiency.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-ops-efficiency.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-ops-efficiency.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-ops-efficiency.<componente>.<evento>` ou `mcp-ops-efficiency.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-ops-efficiency-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-ops-efficiency.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-ops-efficiency.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-ops-efficiency.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-ops-efficiency.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

