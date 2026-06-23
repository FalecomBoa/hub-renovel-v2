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

## Decisões MVP registradas

| ID relacionado | Decisão registrada | Classificação atual | Observação |
| --- | --- | --- | --- |
| DP-01 | Cliente exige nome completo, e-mail, telefone/celular e CPF/CNPJ para salvar | Confirmado pelo usuário | Endereço não é obrigatório no cadastro inicial |
| DP-02 | Endereço pode ser preenchido depois ou durante o orçamento | Confirmado pelo usuário | RG e regras PF/PJ continuam pendentes |
| DP-03 | Consultores/vendedores e gerente podem criar orçamento | Confirmado pelo usuário | Escopo detalhado de usuários reais ainda precisa validação |
| DP-03 | Gerente VN/VD atua sobre VN e VD; gerente VS atua sobre VS | Regra prevista | Administrador atua sobre todos se previsto no perfil |
| DP-04 | MVP deve prever envio por WhatsApp | Confirmado pelo usuário | Forma técnica e evidência de envio/aceite necessitam validação |
| DP-05 | Desconto comercial precisa de aprovação gerencial | Confirmado pelo usuário | Limites e momento da aprovação necessitam validação |
| DP-07 | Padrão inicial de numeração `VN-AAAA-0001` | Confirmado pelo usuário | Sequência única por ano ou por área necessita validação |
| DP-08 | Catálogo inicial será cadastrado manualmente após análise apoiada por IA e revisão humana | Confirmado pelo usuário | Extração automática dentro do app fica fora do MVP |
| DP-13 | PDF A4 real e WhatsApp fazem parte do MVP | Confirmado pelo usuário | Implementação técnica precisa validação |

## Decisões que continuam pendentes após o registro MVP

- **Necessita validação:** sequência única por ano ou separada por área (`VN`, `VD`, `VS`).
- **Necessita validação:** obrigatoriedade final refinada dos campos do orçamento.
- **Necessita validação:** RG, código do cliente, pessoa física e pessoa jurídica.
- **Necessita validação:** percentual/limite de desconto e momento de aprovação gerencial.
- **Necessita validação:** evidência de envio por WhatsApp, aceite e recusa.
- **Necessita validação:** status oficiais de aprovação gerencial na máquina de estados.
- **Necessita validação:** solução técnica para geração de PDF A4 e envio por WhatsApp.
- **Pendente de aprovação:** Storage/Blaze para armazenamento persistente de arquivos.
