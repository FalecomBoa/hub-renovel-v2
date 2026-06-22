# Decisões Pendentes

## Objetivo do documento

Centralizar perguntas abertas, responsáveis sugeridos e impacto para evitar decisões implícitas.

## Informações confirmadas

- **Confirmado pelo usuário:** várias regras ainda dependem de validação de negócio e técnica.
- **Confirmado pelo usuário:** Blaze/Cloud Billing depende de aprovação do diretor.
- **Confirmado pelo usuário:** Storage, App Check, envio, aceite e PDF definitivo não fazem parte desta fase.

## Hipóteses técnicas

- **Hipótese técnica:** decisões serão registradas com data, responsável, justificativa e documentos impactados.
- **Hipótese técnica:** itens bloqueadores deverão ser resolvidos antes do scaffold ou primeiro incremento.

## Regras previstas

| ID | Decisão | Classificação | Responsável sugerido | Impacto |
| --- | --- | --- | --- | --- |
| DP-01 | Campos obrigatórios do cliente | Necessita validação | Negócio/LGPD | dados e UX |
| DP-02 | RG e endereço no orçamento | Necessita validação | Negócio/LGPD | minimização |
| DP-03 | Perfis oficiais e escopos | Necessita validação | Direção/Gestão | autorização |
| DP-04 | Envio e aceite | Necessita validação | Comercial/Jurídico | fluxo e prova |
| DP-05 | Aprovação de desconto | Necessita validação | Direção/Gestão | estados e permissão |
| DP-06 | Edição/versionamento pós-envio | Necessita validação | Comercial | auditoria |
| DP-07 | Numeração e sequência | Necessita validação | Negócio/Técnico | concorrência |
| DP-08 | Catálogo e responsáveis | Necessita validação | Comercial/Admin | governança |
| DP-09 | Stack frontend | Hipótese técnica | Técnico | fundação |
| DP-10 | Ambientes Firebase | Hipótese técnica | Técnico/Direção | isolamento |
| DP-11 | Blaze e Storage | Pendente de aprovação | Diretor | anexos/custo |
| DP-12 | Retenção e direitos LGPD | Necessita validação | Controlador/Jurídico | compliance |
| DP-13 | Critério do piloto | Necessita validação | Product owner | aceite |

- **Regra prevista:** nenhuma decisão pendente será apresentada como requisito definitivo.

## Pontos pendentes

- **Necessita validação:** nomes dos decisores e datas-alvo.
- **Necessita validação:** processo para desempate e mudança de decisão.

## Perguntas de validação

1. Quem é o product owner responsável por decisões do módulo 1?
2. Quem responde por LGPD e segurança na Renovel?
3. Qual prazo e fórum serão usados para resolver DP-01 a DP-13?

## Próximos passos

1. Atribuir responsáveis reais e prioridade.
2. Realizar workshop de negócio para DP-01 a DP-08 e DP-13.
3. Realizar revisão técnica e de segurança para DP-09 a DP-12.
4. Atualizar specs afetadas após cada decisão.
