# Axioma | Motor de recuperação de conhecimento

**Conhecimento especializado, contexto enxuto e respostas com fontes.**

Axioma é um projeto de backend de RAG (Retrieval-Augmented Generation) que busca evidências pertinentes antes de encaminhar uma pergunta ao modelo de linguagem. O objetivo é evitar enviar toda a documentação ao modelo a cada interação.

## Problema

Um modelo genérico não conhece automaticamente os procedimentos, catálogos ou manuais de uma operação. Enviar o acervo completo aumenta o contexto e pode dificultar a identificação da evidência relevante. Axioma separa recuperação e geração para tornar esse processo mais controlável.

## Arquitetura do motor

```mermaid
flowchart LR
  D["Documentação"] --> I["Indexação por trechos"]
  I --> V["Qdrant: busca semântica"]
  I --> T["SQLite FTS5: busca lexical"]
  Q["Consulta"] --> V
  Q --> T
  V --> R["Fusão de resultados (RRF)"]
  T --> R
  R --> C["Contexto e referências"]
  C --> M["Modelo de linguagem"]
  M --> A["Resposta fundamentada"]
```

- **Recuperação híbrida:** combina similaridade semântica e correspondências textuais.
- **Fusão de ranking:** reúne resultados de estratégias diferentes antes da seleção final.
- **Contexto com fontes:** associa trechos recuperados a referências, permitindo inspecionar a fundamentação da resposta.
- **Separação entre motor e modelo:** a recuperação ocorre no backend, sem obrigar a interface do usuário a conhecer a infraestrutura de IA.

## Exemplo ilustrativo

Uma equipe técnica pergunta como proceder diante de uma falha de conectividade. Em vez de responder de memória, o motor localiza os trechos relevantes de um manual fictício, entrega as evidências ao modelo e orienta a resposta com fontes. Se a base não sustenta a conclusão, a lacuna deve ser indicada.

## O que já existe e o que está planejado

| Implementação de referência | Evolução planejada |
| --- | --- |
| Indexação local de documentos de texto | Gestão de documentos e domínios pela API |
| Recuperação vetorial e lexical e integração local com Ollama | Isolamento e administração de bases por cliente |
| Contexto de recuperação e citações | Adaptadores adicionais para provedores externos |
| Pesquisa de representação e recuperação por grafos | Fallback humano, curadoria e atualização incremental após validação |

O projeto explora Python, Qdrant, SQLite FTS5, Ollama, Neo4j e LlamaIndex. As tecnologias de grafos são parte da investigação de recuperação; o fluxo híbrido acima descreve o núcleo apresentado na documentação técnica.

Não são apresentadas métricas de desempenho como garantias: latência, custo, cobertura e qualidade dependem dos documentos, do índice e do modelo escolhido.

## Escopo da vitrine

Documentação pública de arquitetura e decisões de engenharia. O código, as configurações de infraestrutura, as chaves de API e as bases de conhecimento permanecem privados. Nenhum documento de cliente é publicado.

[Ver perfil de Gabriel Barros](https://github.com/gbarrosn)
