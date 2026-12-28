# Axioma

Motor local de recuperação de conhecimento para documentação técnica.

## Problema

Documentação de infraestrutura costuma estar espalhada por manuais e procedimentos, tornando a localização de evidências demorada.

## Solução

O Axioma indexa documentos e combina recuperação lexical, vetorial e por grafos. O contexto recuperado é fornecido ao modelo para elaborar respostas com referências às fontes.

## Arquitetura

```mermaid
flowchart LR
  D[Documentos] --> I[Indexação]
  I --> V[Busca vetorial]
  I --> T[Busca textual]
  I --> G[Grafo]
  V --> R[Recuperação]
  T --> R
  G --> R
  Q[Pergunta] --> R
  R --> L[Modelo local]
  L --> A[Resposta com fontes]
```

## Tecnologias

Python, Qdrant, SQLite FTS5, Neo4j, LlamaIndex, Ollama e Docker Compose.

## Exemplo de uso

Uma pergunta sobre diagnóstico de rede pode recuperar trechos relevantes de procedimentos técnicos. A resposta deve indicar as fontes e informar quando a evidência é insuficiente.

## Escopo

Vitrine de arquitetura e funcionamento. O código e as bases privadas de conhecimento permanecem separados. Exemplos públicos devem usar documentação fictícia ou autorizada.
