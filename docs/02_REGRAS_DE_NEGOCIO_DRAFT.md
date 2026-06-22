# Regras de Negócio - Draft

## Objetivo do documento

Reunir regras previstas para validação, sem tratá-las como definitivas antes da aprovação dos responsáveis.

## Informações confirmadas

- **Confirmado pelo usuário:** cliente precede e centraliza a criação do orçamento.
- **Confirmado pelo usuário:** valores comerciais são preenchidos manualmente.
- **Confirmado pelo usuário:** orçamento pode ser rascunhado, impresso, enviado e convertido quando aplicável.
- **Confirmado pelo usuário:** observações comerciais e internas possuem públicos diferentes.

## Hipóteses técnicas

- **Hipótese técnica:** CPF/CNPJ será armazenado normalizado e exibido formatado.
- **Hipótese técnica:** orçamento enviado guardará snapshot de cliente, veículo e condições comerciais.
- **Hipótese técnica:** histórico será append-only para eventos relevantes.

## Regras previstas

| ID | Regra prevista | Estado |
| --- | --- | --- |
| RN-001 | Buscar cliente antes de permitir novo cadastro | Necessita validação |
| RN-002 | Impedir CPF/CNPJ duplicado após normalização | Regra prevista |
| RN-003 | Registrar criação, atualização e responsável do cliente | Regra prevista |
| RN-004 | Permitir vários orçamentos por cliente | Confirmado pelo usuário |
| RN-005 | Exigir dados mínimos antes de enviar ou converter | Necessita validação |
| RN-006 | Exigir validade vigente para conversão | Regra prevista |
| RN-007 | Versionar ou historiar alteração após envio | Regra prevista |
| RN-008 | Registrar toda transição de status | Regra prevista |
| RN-009 | Não exibir observações internas ao cliente | Regra prevista |
| RN-010 | Opcionais não selecionados não aparecem na proposta | Regra prevista |
| RN-011 | Alteração local de item não muda catálogo padrão | Necessita validação |
| RN-012 | Preço final não é derivado automaticamente do catálogo | Confirmado pelo usuário |

## Pontos pendentes

- **Necessita validação:** obrigatoriedade de RG e endereço.
- **Necessita validação:** permissões por status e limites de desconto.
- **Necessita validação:** cancelamento, reabertura, expiração e clonagem.

## Perguntas de validação

1. Quais campos tornam cliente e orçamento completos?
2. Qual evento marca um orçamento como enviado ou aceito?
3. É permitido reabrir orçamento recusado, expirado ou cancelado?
4. Alterações após envio criam nova versão automaticamente?

## Próximos passos

1. Revisar cada regra com responsável de negócio.
2. Atribuir prioridade e critério de aceite às regras aprovadas.
3. Derivar validações e testes apenas após aprovação.
