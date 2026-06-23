# Fluxos Previstos

## Objetivo do documento

Descrever jornadas operacionais de alto nível e seus pontos de decisão.

## Informações confirmadas

- **Confirmado pelo usuário:** o fluxo principal passa por login, autorização, cliente, veículo, pagamento, revisão e ações finais.
- **Confirmado pelo usuário:** o orçamento pode ser salvo como rascunho, impresso, enviado e convertido.
- **Confirmado pelo usuário:** o sistema terá busca e gestão de orçamentos.

## Hipóteses técnicas

- **Hipótese técnica:** rascunho poderá ser salvo entre etapas sem exigir todos os campos finais.
- **Hipótese técnica:** ações indisponíveis retornarão motivo explícito ao usuário.
- **Hipótese técnica:** transições críticas usarão confirmação e auditoria.

## Regras previstas

### Fluxo A - Acesso

1. Usuário autentica com Google.
2. Sistema verifica e-mail/domínio, cadastro ativo, perfil e permissões.
3. Acesso é liberado ou negado com registro apropriado.

### Fluxo B - Cliente e orçamento

1. Consultor inicia novo orçamento.
2. Busca cliente por CPF/CNPJ ou outros identificadores.
3. Seleciona cliente existente ou cria novo, após checagem de duplicidade.
4. Confirma dados do cliente.
5. Seleciona veículo, versão, características, itens e opcionais.
6. Informa manualmente condições comerciais.
7. Revisa a prévia e salva rascunho.
8. Quando completo e permitido, imprime, envia ou converte.

### Fluxo C - Pós-envio

1. Registrar envio e versão apresentada.
2. Marcar retorno como aguardando, aceito ou recusado conforme processo validado.
3. Atualizar validade se expirada.
4. Converter orçamento elegível em processo de venda.

### Fluxo D - Gestão

1. Buscar por número, cliente, CPF/CNPJ ou veículo.
2. Filtrar por status e visualizar preço, validade e consultor.
3. Abrir, editar ou converter conforme status e permissão.

## Pontos pendentes

- **Necessita validação:** salvamento automático versus manual.
- **Necessita validação:** aceite formal versus registro manual.
- **Necessita validação:** canal de envio e retorno.
- **Necessita validação:** comportamento ao sair com alterações não salvas.

## Perguntas de validação

1. Em quais etapas o rascunho deve ser persistido?
2. Quem e como registra aceite ou recusa?
3. Qual ação é permitida após expiração?
4. A conversão deve ser reversível?

## Próximos passos

1. Validar fluxos com consultores e gestores.
2. Definir estados, pré-condições e mensagens de erro.
3. Criar critérios de aceite por jornada antes da implementação.

## Decisões MVP incorporadas aos fluxos

- **Confirmado pelo usuário:** cadastro inicial de cliente exige nome completo, e-mail, telefone/celular e CPF/CNPJ; endereço pode ser preenchido depois ou durante o orçamento.
- **Confirmado pelo usuário:** orçamento do MVP exige cliente vinculado, modelo, versão, motorização, câmbio/transmissão, ano/modelo, cor quando disponível ou informada manualmente, valor de tabela, desconto mesmo que zero, entrada mesmo que zero, valor final faturado, emissão e validade.
- **Confirmado pelo usuário:** opcionais/acessórios e financiamento/parcelamento não bloqueiam a geração do orçamento no MVP.
- **Confirmado pelo usuário:** o fluxo de saída deve gerar PDF A4 real e permitir impressão a partir do PDF.
- **Confirmado pelo usuário:** o fluxo deve prever envio por WhatsApp.
- **Regra prevista:** se houver desconto maior que zero, o fluxo deve exigir aprovação gerencial antes de envio ao cliente ou antes de conversão.
- **Necessita validação:** se a aprovação ocorre antes do envio, antes da conversão ou em ambos os momentos.
- **Necessita validação:** como registrar evidência de envio, aceite e recusa.
