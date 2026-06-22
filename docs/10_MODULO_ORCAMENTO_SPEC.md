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
- **Hipótese técnica:** a prévia será derivada de dados estruturados, sem armazenar PDF nesta fase.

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

- **Fora do escopo da fase 1:** PDF definitivo, envio real, aceite online e processo de venda completo.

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
