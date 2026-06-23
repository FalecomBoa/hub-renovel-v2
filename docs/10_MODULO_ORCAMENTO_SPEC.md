# Módulo de Orçamento - SPEC

## Objetivo do documento

Especificar o primeiro fluxo comercial do Hub Renovel V2, seus dados, estados, ações e limites.

## Informações confirmadas

- **Confirmado pelo usuário:** todo novo orçamento começa pela localização ou criação de um cliente.
- **Confirmado pelo usuário:** as etapas são Dados do Cliente, Veículo, Pagamento e Revisão/Prévia.
- **Confirmado pelo usuário:** valores comerciais são informados manualmente pelo consultor.
- **Confirmado pelo usuário:** ações previstas: salvar rascunho, imprimir A4, enviar e converter em processo de venda.
- **Confirmado pelo usuário:** busca por número, cliente, CPF/CNPJ e veículo; filtros por status.

## Hipóteses técnicas

- **Hipótese técnica:** orçamento manterá vínculo ao cliente e snapshots dos dados exibidos na versão enviada.
- **Hipótese técnica:** totais e descontos serão representados em centavos para evitar erro de ponto flutuante.
- **Hipótese técnica:** uma máquina de estados validará transições e permissões.
- **Hipótese técnica:** a prévia/PDF A4 será derivada de dados estruturados; armazenamento persistente de PDF não entra sem aprovação de Storage/Blaze.

## Regras previstas

### Dados conceituais

- Identificação: número, status, versão, emissão e validade.
- Responsáveis: consultor, criador e último editor.
- Cliente: vínculo e snapshot aplicável.
- Veículo: modelo, versão, motorização, câmbio, ano/modelo, cor e chassi opcional.
- Conteúdo: itens de série, opcionais, acessórios e observações.
- Comercial: tabela, desconto, entrada, valor final, financiamento/parcelamento.
- Auditoria: criação, atualização e eventos de status.

### Etapas e validações

1. **Dados do Cliente:** buscar, selecionar ou cadastrar; confirmar dados mínimos.
2. **Veículo:** selecionar base técnica e personalizar itens quando permitido.
3. **Pagamento:** informar valores, validade e condições manualmente.
4. **Revisão:** separar conteúdo público e interno, validar completude e gerar prévia.

### Status preliminares

| Status | Significado | Saídas previstas |
| --- | --- | --- |
| Rascunho | incompleto ou não enviado | editar, excluir/cancelar a validar |
| Enviado ao cliente | versão compartilhada | aguardar retorno, versionar alteração |
| Aguardando retorno | contato realizado | aceitar, recusar, expirar |
| Aceito | confirmação registrada | converter se elegível |
| Recusado | cliente não prosseguiu | consultar, possível clonagem a validar |
| Expirado | validade ultrapassada | atualizar validade antes de converter |
| Convertido | originou processo de venda | somente consulta/ações a validar |
| Cancelado | encerrado internamente | somente consulta/reabertura a validar |

### Invariantes

- **Regra prevista:** incompleto não pode ser enviado nem convertido.
- **Regra prevista:** vencido exige nova validade antes de conversão.
- **Regra prevista:** alteração após envio gera versão ou histórico identificável.
- **Regra prevista:** toda transição registra ator, data, origem e ação.
- **Regra prevista:** observação interna não integra prévia, impressão ou envio.
- **Regra prevista:** apenas opcionais selecionados aparecem na proposta.

### Prévia

Deve incluir Renovel, número, cliente, consultor, validade, veículo, itens/destaques, opcionais, pagamento, valor final, emissão e identificação/assinatura do responsável.

- **Fora do escopo da fase 1:** armazenamento persistente de PDF/anexos, integração automatizada de envio, aceite online formal e processo de venda completo.

## Pontos pendentes

- **Necessita validação:** campos mínimos por ação e obrigatoriedade de chassi.
- **Necessita validação:** fórmula e limites para entrada, desconto e valor final.
- **Necessita validação:** formato/natureza da assinatura.
- **Necessita validação:** transições, edição, cancelamento, clonagem e versionamento.
- **Necessita validação:** `VN-ANO-SEQUENCIAL`, sequência global/anual/unidade e prefixos.
- **Necessita validação:** canal de envio, aceite e aprovação gerencial.

## Perguntas de validação

1. Quais campos são obrigatórios para salvar, enviar e converter?
2. Como desconto, entrada e valor final se relacionam e são aprovados?
3. Enviado e Aguardando retorno são estados distintos ou um único estado?
4. Qual evento e evidência registram aceite?
5. Quem pode editar, enviar, cancelar, reabrir e converter em cada status?
6. Qual é a regra oficial de numeração?

## Próximos passos

1. Validar máquina de estados e matriz de ações.
2. Aprovar campos, cálculos e conteúdo da prévia.
3. Especificar critérios de aceite e casos de teste antes da implementação.

## Decisões MVP de orçamento

### Campos obrigatórios para gerar orçamento

**Confirmado pelo usuário:** no MVP, são obrigatórios para gerar orçamento:

- cliente vinculado;
- modelo;
- versão;
- motorização;
- câmbio/transmissão;
- ano/modelo;
- cor do veículo, quando disponível ou informada manualmente;
- valor de tabela;
- desconto comercial, mesmo que zero;
- entrada solicitada, mesmo que zero;
- valor final faturado;
- data de emissão;
- validade da proposta.

**Confirmado pelo usuário:** opcionais/acessórios e financiamento/parcelamento não são obrigatórios para gerar orçamento no MVP.

**Necessita validação:** a obrigatoriedade exata ainda pode ser refinada, mas esta lista orienta o MVP.

### Numeração e áreas comerciais

**Confirmado pelo usuário:** padrão inicial de numeração: `VN-AAAA-0001`, por exemplo `VN-2026-0001`.

**Confirmado pelo usuário:** áreas comerciais previstas:

- `VN` - Venda de Novos;
- `VD` - Venda Direta, incluindo PCD, CNPJ, taxista e produtor rural;
- `VS` - Venda de Seminovos.

**Regra prevista:** futuramente a numeração poderá usar prefixo por área: `VN-2026-0001`, `VD-2026-0001`, `VS-2026-0001`.

**Necessita validação:** sequência única por ano ou separada por área.

### Responsáveis e permissões do orçamento

**Confirmado pelo usuário:** cada orçamento deve registrar área comercial, consultor responsável, gerente/gestão responsável, data de criação e usuário criador.

**Confirmado pelo usuário:** consultores/vendedores e gerente podem criar orçamento.

**Confirmado pelo usuário:** consultor pode editar os orçamentos que ele mesmo criou, respeitando regras de status.

**Confirmado pelo usuário:** gerente pode editar todos os orçamentos dentro da sua gerência.

**Confirmado pelo usuário:** consultor pode converter seus próprios orçamentos e gerente pode converter todos os orçamentos dentro da sua gerência.

**Regra prevista:** gerente VN/VD atua sobre `VN` e `VD`; gerente VS atua sobre `VS`; administrador atua sobre todos, se previsto no perfil.

### Aprovação gerencial de desconto

**Confirmado pelo usuário:** desconto comercial precisa de aprovação do gerente.

**Regra prevista para o MVP:** desconto comercial maior que zero exige aprovação gerencial antes de envio ao cliente ou antes de conversão em Processo de Venda.

**Regra prevista:** registrar marcador/status como aguardando aprovação gerencial, aprovado pelo gerente ou reprovado/ajuste solicitado.

**Necessita validação:** definir se todo desconto exige aprovação ou se haverá limite/percentual, e se a aprovação ocorre antes do envio, antes da conversão ou em ambos.

### PDF A4 e WhatsApp

**Confirmado pelo usuário:** o MVP deve gerar PDF A4 real do orçamento.

**Confirmado pelo usuário:** impressão, quando necessária, será feita a partir do PDF gerado.

**Confirmado pelo usuário:** o MVP deve prever envio por WhatsApp.

**Necessita validação técnica:** definir como gerar o PDF, como abrir fluxo assistido do WhatsApp/Web, como anexar ou orientar envio do arquivo e qual evidência será registrada.
