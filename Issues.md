# Issues de implementação (tracer bullets)

Todas com label `ready-for-agent`. Implementação entra na `main` via pull request, uma issue por vez, na ordem da fronteira.

| Issue | Título | Bloqueada por |
|---|---|---|
| #1 | Scaffold do workspace e portões de qualidade | — |
| #2 | Núcleo de tipos tolerantes com os 16 blocos | #1 |
| #3 | Persistência de frames e happenings em SQLite | #1 |
| #4 | Servidor HTTP que recebe os POSTs do jogo | #2, #3 |
| #5 | Install da config e gestão do token | #1 |
| #6 | Ciclo de vida up/down/status | #4, #5 |
| #7 | Logs de happenings com filtros e follow | #3 |
| #8 | Endurecimento ponta a ponta e portões finais | #1–#7 |

**Fronteira inicial:** só a #1. Ao fechar a #1, a fronteira vira #2, #3, #5 em paralelo.

Workflow por issue: branch → implementa → PR → merge → atualiza `main` local → próxima da fronteira.
