# Plano de Implementacao do Modulo 1 - Cliente e Orcamento

> **Para agentes executores:** antes de iniciar qualquer implementacao futura, reler `AGENTS.md`, `docs/01_SPEC_MASTER.md`, `docs/10_MODULO_ORCAMENTO_SPEC.md`, `docs/11_CATALOGO_VEICULOS_SPEC.md`, `docs/12_CADASTRO_CLIENTE_SPEC.md`, `docs/13_SEGURANCA_E_LGPD.md` e este plano. Este documento nao autoriza scaffold, dependencias, SDK, telas, rotas, componentes, colecoes reais, rules, commit ou push.

## Objetivo do documento

Definir um plano tecnico detalhado para a implementacao futura do Modulo Funcional 1 do Hub Renovel V2, mantendo desenvolvimento SPEC Driven, menor privilegio, LGPD por desenho e separacao clara entre decisoes confirmadas, hipoteses tecnicas e pontos que ainda precisam de validacao.

## Base documental lida

- `README.md`
- `AGENTS.md`
- todos os arquivos versionados em `docs/00_...` ate `docs/15_...`

## Escopo exato do Modulo 1

**Confirmado pelo usuario:** o Modulo Funcional 1 combina Cadastro de Cliente, Novo Orcamento e Gestao de Orcamentos.

**Confirmado pelo usuario:** todo novo orcamento comeca pela localizacao ou criacao de um cliente.

**Confirmado pelo usuario:** as etapas do orcamento sao Dados do Cliente, Veiculo, Pagamento e Revisao/Previa.

**Confirmado pelo usuario:** valores comerciais sao informados manualmente pelo consultor; catalogo e base tecnica nao calculam automaticamente o preco final.

**Confirmado pelo usuario:** acoes previstas incluem salvar rascunho, imprimir A4, enviar e Converter em Processo de Venda.

**Confirmado pelo usuario:** a busca de orcamentos deve considerar numero, cliente, CPF/CNPJ e veiculo, com filtros por status.

**Regra prevista:** o modulo deve operar com autenticacao Google e autorizacao interna por usuario ativo, perfil, permissao e escopo antes de expor dados.

**Regra prevista:** observacoes internas nunca integram previa, impressao ou envio ao cliente.

## MVP recomendado

**Recomendacao tecnica:** considerar como MVP do Modulo 1 um fluxo interno completo, testavel com dados ficticios/controlados, contendo:

1. Autenticacao Google com autorizacao interna minima.
2. Cadastro, edicao controlada e busca de clientes.
3. Prevencao de duplicidade por CPF/CNPJ normalizado.
4. Criacao de orcamento vinculado a cliente e consultor.
5. Wizard de quatro etapas: Dados do Cliente, Veiculo, Pagamento e Revisao/Previa.
6. Catalogo tecnico minimo publicado e selecionavel.
7. Snapshot do cliente, veiculo, itens e condicoes comerciais no orcamento.
8. Itens de serie carregados do catalogo e ajustaveis no orcamento conforme permissao aprovada.
9. Opcionais/acessorios selecionaveis ou adicionados manualmente conforme permissao aprovada.
10. Valores comerciais em centavos, preenchidos manualmente.
11. Geração real de PDF A4, com impressão a partir do PDF e sem armazenamento persistente sem aprovação de Storage/Blaze.
12. Gestao de orcamentos com lista, busca, filtros e acoes permitidas por status/permissao.
13. Maquina de estados inicial com auditoria de transicoes.
14. Testes automatizados de validacao, autorizacao, estados, snapshots e separacao entre conteudo publico/interno.

## Fora do MVP

**Fora do escopo da fase 1:** copiar codigo, arquitetura, componentes ou configuracoes do app antigo do Google AI Studio.

**Fora do escopo da fase 1:** extracao automatica de catalogos dentro do app.

**Fora do escopo da fase 1:** Storage, anexos, uploads, documentos binarios e armazenamento persistente de PDF sem aprovação específica.

**Fora do escopo da fase 1:** integração automatizada de envio, aceite online formal, armazenamento persistente de PDF/anexos e processo de venda completo.

**Fora do escopo da fase 1:** integracao financeira, simulacao de financiamento, autorizacao de pagamento via cartao e calculos comerciais automaticos definitivos.

**Fora do escopo da fase 1:** dashboards, tutoriais, arquivos uteis, administracao completa de usuarios e catalogo administrativo completo, salvo recorte minimo necessario ao orcamento.

**Pendente de aprovacao:** Blaze, Cloud Storage, App Check e qualquer recurso com cobranca.

## Stack recomendada

**Hipotese tecnica recomendada:** React + TypeScript + Vite para frontend desktop-first e responsivo.

**Hipotese tecnica recomendada:** Firebase Authentication com provedor Google para identidade.

**Hipotese tecnica recomendada:** Firestore para dados estruturados de usuarios autorizados, clientes, orcamentos, catalogo tecnico minimo e auditoria.

**Hipotese tecnica recomendada:** Firebase Emulator Suite para testes locais futuros, antes de abrir rules ou usar dados reais.

**Hipotese tecnica recomendada:** Vitest e React Testing Library para regras de dominio, componentes e fluxos; Playwright para testes ponta a ponta quando houver interface.

**Hipotese tecnica recomendada:** ESLint, TypeScript strict, formatacao automatizada e validacao em CI antes do primeiro codigo funcional ser aceito.

**Necessita validacao:** stack final, ambientes Firebase, estrategia de CI, regioes, politica de backup e processo de homologacao.

## Estrutura inicial de pastas sugerida

**Hipotese tecnica:** a estrutura deve separar UI, casos de uso, dominio e acesso a dados. Nenhuma pasta abaixo deve ser criada ate a fase de implementacao ser aprovada.

```text
src/
  app/
    providers/
    routes/
    shell/
  domains/
    access/
      model/
      services/
    customers/
      model/
      validation/
      services/
      ui/
    quotes/
      model/
      validation/
      state-machine/
      services/
      ui/
    catalog/
      model/
      services/
      ui/
    audit/
      model/
      services/
  shared/
    firebase/
    formatting/
    money/
    permissions/
    printing/
    ui/
tests/
  unit/
  integration/
  e2e/
firebase/
  rules/
  tests/
```

**Recomendacao tecnica:** iniciar a implementacao futura por modelos e testes de dominio antes de telas, porque as maiores incertezas estao em validacao, status, permissao e snapshots.

## Modelo inicial de dados no Firestore

**Hipotese tecnica:** todos os nomes abaixo sao proposta de modelagem, nao colecoes criadas.

**Regra prevista:** manter Firestore fechado por padrao ate rules e testes positivos/negativos serem aprovados.

**Regra prevista:** nao armazenar documentos/binarios no Firestore.

**Regra prevista:** usar dados ficticios em desenvolvimento e homologacao salvo aprovacao formal de uso de dados reais.

### Colecoes previstas

| Colecao | Finalidade | Estado |
| --- | --- | --- |
| `users` | usuarios internos autorizados, perfil, status e escopo | Hipotese tecnica |
| `customers` | cadastro central de clientes | Hipotese tecnica |
| `quotes` | orcamentos, status, snapshots e condicoes comerciais | Hipotese tecnica |
| `quoteVersions` | versoes apresentadas/enviadas quando estrategia for aprovada | Hipotese tecnica |
| `catalogVehicles` | modelos, versoes, anos/modelo e dados tecnicos publicados | Hipotese tecnica |
| `catalogVersions` | origem, revisao, publicacao e governanca do catalogo | Hipotese tecnica |
| `auditEvents` | eventos relevantes de criacao, edicao, status e autorizacao | Hipotese tecnica |

**Alternativa tecnica a validar:** `quoteVersions` pode ser subcolecao de `quotes/{quoteId}/versions` se a consulta principal for sempre por orcamento; pode ser colecao raiz se relatorios/auditoria global forem prioridade.

### Campos previstos para `users`

| Campo | Tipo sugerido | Observacao |
| --- | --- | --- |
| `email` | string | e-mail autenticado pelo Google |
| `displayName` | string | nome para exibicao |
| `active` | boolean | usuario inativo deve ser bloqueado |
| `role` | string | admin, diretor, gerente, financeiro_rh, consultor, colaborador |
| `permissions` | array/string map | permissoes explicitas por acao |
| `unitId` | string/null | escopo de unidade, se aprovado |
| `teamId` | string/null | escopo de equipe, se aprovado |
| `createdAt` | timestamp | auditoria |
| `updatedAt` | timestamp | auditoria |

### Campos previstos para clientes

| Campo | Tipo sugerido | Estado |
| --- | --- | --- |
| `name` | string | Confirmado pelo usuario |
| `documentType` | `cpf` ou `cnpj` | Hipotese tecnica |
| `documentNormalized` | string | Regra prevista para deduplicacao |
| `documentFormatted` | string | Hipotese tecnica para exibicao |
| `personType` | `individual` ou `company` | Necessita validacao |
| `legalName` | string/null | Necessita validacao para pessoa juridica |
| `rg` | string/null | Necessita validacao |
| `customerCode` | string/null | Necessita validacao |
| `email` | string/null | Regra prevista |
| `phone` | string/null | Regra prevista |
| `whatsapp` | string/null | Regra prevista se separado de telefone |
| `address.zipCode` | string/null | Necessita validacao |
| `address.street` | string/null | Necessita validacao |
| `address.number` | string/null | Necessita validacao |
| `address.complement` | string/null | Necessita validacao |
| `address.district` | string/null | Necessita validacao |
| `address.city` | string/null | Necessita validacao |
| `address.state` | string/null | Necessita validacao |
| `internalNotes` | string/null | Regra prevista, acesso restrito |
| `createdBy` | user ref/id | Regra prevista |
| `createdAt` | timestamp | Regra prevista |
| `updatedBy` | user ref/id | Regra prevista |
| `updatedAt` | timestamp | Regra prevista |

**Regra prevista:** `documentNormalized` deve ser validado por formato e digitos, mas isso nao comprova identidade.

**Regra prevista:** criar cliente exige busca previa e controle de concorrencia para evitar duplicidade logica.

### Campos previstos para orcamentos

| Grupo | Campos sugeridos | Estado |
| --- | --- | --- |
| Identificacao | `quoteNumber`, `status`, `version`, `issuedAt`, `validUntil` | Regra prevista / necessita validacao para numeracao |
| Responsaveis | `consultantId`, `createdBy`, `updatedBy` | Regra prevista |
| Cliente | `customerId`, `customerSnapshot` | Hipotese tecnica |
| Veiculo | `vehicleSnapshot` com modelo, versao, motor, cambio, ano/modelo, cor, chassi opcional | Regra prevista |
| Catalogo | `catalogVersionId`, `catalogSourceSnapshot` | Hipotese tecnica |
| Itens de serie | `standardItems[]` com descricao, categoria, origem, selecionado, ordem | Regra prevista |
| Opcionais/acessorios | `optionalItems[]` com descricao, observacao, tratamento comercial, valor em centavos opcional | Regra prevista |
| Comercial | `priceTableCents`, `discountCents`, `downPaymentCents`, `finalPriceCents`, `paymentNotes`, `financing` | Regra prevista / necessita validacao de formulas |
| Conteudo publico | `commercialNotes` | Regra prevista |
| Conteudo interno | `internalNotes` | Regra prevista, acesso restrito |
| Auditoria | `createdAt`, `updatedAt`, `statusEvents[]` ou eventos em `auditEvents` | Regra prevista |

**Hipotese tecnica:** valores monetarios devem ser armazenados em centavos.

**Necessita validacao:** formula oficial entre valor de tabela, desconto, entrada, valor final e financiamento.

**Necessita validacao:** regra oficial de numeracao, incluindo prefixo, ano, unidade e sequencia.

## Status de orcamento

**Status preliminares extraidos da SPEC:**

| Status | Significado | Acoes previstas |
| --- | --- | --- |
| `draft` | rascunho incompleto ou nao enviado | editar, salvar, eventualmente cancelar/excluir a validar |
| `sent_to_customer` | versao compartilhada com o cliente | aguardar retorno, versionar alteracao |
| `waiting_response` | contato realizado e retorno pendente | aceitar, recusar, expirar |
| `accepted` | confirmacao registrada | converter se elegivel |
| `rejected` | cliente nao prosseguiu | consultar, possivel clonagem a validar |
| `expired` | validade ultrapassada | atualizar validade antes de converter |
| `converted` | originou processo de venda | consulta e acoes futuras a validar |
| `cancelled` | encerrado internamente | consulta, reabertura a validar |

**Necessita validacao:** se `sent_to_customer` e `waiting_response` serao estados distintos.

**Necessita validacao:** quem pode editar, enviar, cancelar, reabrir, aceitar, recusar, expirar e converter em cada status.

**Regra prevista:** toda transicao de status registra ator, data, origem e acao.

## Regras de autorizacao

**Confirmado pelo usuario:** login Google isoladamente nao libera acesso.

**Regra prevista:** negar por padrao e conceder pelo menor privilegio.

**Regra prevista:** verificar autorizacao por acao e recurso; menus ocultos nao substituem rules/servico.

**Regra prevista:** usuario inativo perde acesso mesmo com sessao Google valida.

**Regra prevista:** consultas devem respeitar perfil, permissao, unidade/equipe/propriedade quando aplicavel.

**Hipotese tecnica:** matriz inicial por capacidade:

| Capacidade | Admin | Diretor | Gerente | Consultor | Financeiro/RH | Colaborador |
| --- | --- | --- | --- | --- | --- | --- |
| Criar cliente/orcamento | Sim | A validar | Sim | Sim | Nao previsto | A validar |
| Ver orcamento proprio | Sim | Sim | Sim | Sim | A validar | A validar |
| Ver orcamento da equipe | Sim | Sim | Sim | A validar | A validar | Nao previsto |
| Enviar orcamento | Sim | A validar | Sim | A validar | Nao previsto | Nao previsto |
| Converter em processo | Sim | A validar | A validar | A validar | Nao previsto | Nao previsto |
| Ver observacao interna | Sim | A validar | Sim | A validar | A validar | Nao previsto |
| Gerenciar catalogo padrao | Sim | A validar | A validar | Nao previsto | Nao previsto | Nao previsto |

**Necessita validacao:** escopo de gerente, permissao de consultor sobre orcamento de outro consultor e acumulacao/configuracao de perfis.

## Regras de validacao

### Cliente

- **Regra prevista:** buscar cliente antes de permitir novo cadastro.
- **Regra prevista:** impedir duplicidade por CPF/CNPJ normalizado.
- **Regra prevista:** validar formato e digitos de CPF/CNPJ.
- **Necessita validacao:** campos minimos para criar cliente.
- **Necessita validacao:** obrigatoriedade de RG, endereco e codigo de cliente.
- **Regra prevista:** observacoes internas devem ser restritas e minimizadas.

### Orcamento

- **Regra prevista:** orcamento deve estar vinculado a cliente e consultor.
- **Regra prevista:** orcamento incompleto nao pode ser enviado nem convertido.
- **Regra prevista:** orcamento vencido exige nova validade antes de conversao.
- **Regra prevista:** opcionais nao selecionados nao aparecem na proposta.
- **Regra prevista:** observacao interna nao aparece na previa, impressao ou envio.
- **Regra prevista:** alteracao apos envio gera versao ou historico identificavel.
- **Necessita validacao:** campos obrigatorios para salvar, enviar e converter.
- **Necessita validacao:** chassi obrigatorio ou opcional.
- **Necessita validacao:** aprovacao de desconto e limites comerciais.

### Catalogo

- **Regra prevista:** catalogo e base tecnica, nao fonte automatica de preco final.
- **Regra prevista:** edicao local no orcamento nao altera base padrao.
- **Regra prevista:** alteracao da base nao modifica orcamentos existentes.
- **Necessita validacao:** se consultor pode remover item padrao.
- **Necessita validacao:** compatibilidade entre cor, opcional, ano/modelo e versao.

## Paginas e telas previstas

**Hipotese tecnica:** as telas abaixo devem ser planejadas, mas nao criadas nesta etapa.

1. Login e acesso negado/autorizacao pendente.
2. Layout interno autenticado com navegacao modular permitida por perfil.
3. Busca global limitada por permissao.
4. Cadastro/edicao de cliente.
5. Busca e selecao de cliente para novo orcamento.
6. Novo Orcamento - etapa Dados do Cliente.
7. Novo Orcamento - etapa Veiculo.
8. Novo Orcamento - etapa Pagamento.
9. Novo Orcamento - etapa Revisao/Previa.
10. Gestao de Orcamentos com busca, filtros, lista/cards e acoes.
11. Visualizacao detalhada de orcamento salvo.
12. Pagina/estado de impressao A4.

**Melhoria recomendada:** preservar a clareza do wizard de quatro etapas da referencia visual, redesenhando acessibilidade, responsividade, permissoes, erros e protecao de dados.

## Componentes principais

**Hipotese tecnica:** componentes futuros devem ser pequenos, testaveis e orientados ao dominio.

- `AppShell`
- `AuthorizedRoute`
- `PermissionGate`
- `CustomerSearch`
- `CustomerForm`
- `DuplicateCustomerWarning`
- `QuoteWizard`
- `QuoteStepIndicator`
- `VehicleSelector`
- `StandardItemsEditor`
- `OptionalItemsEditor`
- `CommercialConditionsForm`
- `PublicAndInternalNotesFields`
- `QuotePreviewA4`
- `QuoteActionsBar`
- `QuoteStatusBadge`
- `QuoteFilters`
- `QuoteList`
- `AuditTrailPanel`

**Regra prevista:** componentes de previa/impressao devem receber somente dados publicos ou snapshots sanitizados, evitando qualquer dependencia acidental de `internalNotes`.

## Fluxo de criacao de orcamento

1. Usuario autentica com Google.
2. Sistema verifica usuario autorizado, ativo, perfil, permissao e escopo.
3. Usuario inicia Novo Orcamento.
4. Sistema solicita busca de cliente por CPF/CNPJ, nome ou contato conforme permissao.
5. Usuario seleciona cliente existente ou cria novo cliente apos checagem de duplicidade.
6. Sistema cria rascunho vinculado a cliente e consultor quando a acao for permitida.
7. Usuario confirma dados do cliente e avanca.
8. Usuario seleciona modelo, versao, ano/modelo, motor, cambio, cor e chassi quando aplicavel.
9. Sistema carrega itens de serie, opcionais e acessorios do catalogo publicado.
10. Usuario ajusta itens somente conforme permissao e registra opcionais/acessorios do orcamento.
11. Usuario informa manualmente valor de tabela, desconto, entrada, valor final, validade e condicoes.
12. Sistema valida campos minimos da acao pretendida.
13. Usuario revisa previa A4 sem observacoes internas.
14. Usuario salva rascunho, imprime A4, registra envio ou converte conforme status, validade, completude e permissao.
15. Sistema registra auditoria da acao e, se aplicavel, snapshot/versao apresentada.

## Estrategia para catalogo tecnico

**Confirmado pelo usuario:** catalogos atualizados serao fornecidos pelo responsavel do projeto.

**Confirmado pelo usuario:** extracao pode ser manual ou assistida por IA/Codex, sempre com revisao humana antes da base oficial.

**Fora do escopo da fase 1:** extracao automatica dentro do app.

**Recomendacao tecnica:** para o MVP, tratar catalogo como base minima controlada, publicada por processo administrativo fora do fluxo do consultor.

**Hipotese tecnica:** cada versao publicada deve registrar origem, responsavel, revisor, data de publicacao, vigencia e status.

**Regra prevista:** novos orcamentos usam apenas catalogo publicado.

**Regra prevista:** orcamentos existentes preservam snapshot e nao mudam retroativamente quando o catalogo for atualizado.

## Estrategia para itens de serie

**Regra prevista:** itens de serie devem ser carregados conforme modelo, versao e ano/modelo quando aplicavel.

**Hipotese tecnica:** cada item deve ter categoria, descricao, ordem, origem (`catalog` ou `manual`), indicador de selecao e possivel justificativa de alteracao.

**Necessita validacao:** consultor pode remover item padrao, editar descricao ou apenas adicionar observacoes locais?

**Recomendacao tecnica:** disponibilizar restauracao do padrao no orcamento, sem alterar a base padrao.

## Estrategia para opcionais e acessorios

**Regra prevista:** opcionais nao selecionados nao aparecem na proposta.

**Regra prevista:** opcionais manuais ficam vinculados somente ao orcamento.

**Recomendacao tecnica:** representar opcionais/acessorios com um tratamento comercial explicito:

- `included`: incluso.
- `on_request`: sob consulta.
- `priced`: com valor informado em centavos.

**Necessita validacao:** preco de opcional sera obrigatorio, opcional ou sob consulta.

**Necessita validacao:** quem pode criar item rapido, excluir item e aprovar tratamento comercial.

## Estrategia para previa/impressao A4

**Confirmado pelo usuario:** imprimir A4 e acao prevista.

**Fora do escopo da fase 1:** armazenamento persistente de PDF/anexos sem aprovação específica de Storage/Blaze.

**Confirmado pelo usuario:** o MVP deve gerar PDF A4 real; a impressão será feita a partir do PDF gerado.

**Regra prevista:** previa deve incluir Renovel, numero, cliente, consultor, validade, veiculo, itens/destaques, opcionais selecionados, pagamento, valor final, emissao e identificacao/assinatura do responsavel.

**Regra prevista:** previa nao deve incluir observacoes internas.

**Necessita validacao:** layout final, assinatura, dados do consultor, numeracao, rodape, termos comerciais e conteudo obrigatorio.

## Riscos tecnicos

| Risco | Impacto | Mitigacao recomendada |
| --- | --- | --- |
| Decisoes P0 abertas virarem comportamento implicito | retrabalho e regra errada | aprovar DP-01 a DP-13 antes do scaffold funcional |
| Duplicidade de cliente por concorrencia | dados inconsistentes | validar estrategia de unicidade e transacao antes da implementacao |
| Numeracao sequencial em ambiente concorrente | numeros duplicados ou pulados | decidir se exige Cloud Functions/backend ou outro mecanismo confiavel |
| Rules permissivas demais | vazamento de dados pessoais/comerciais | testes positivos e negativos de rules antes de liberar dados |
| Observacao interna vazar na proposta | risco LGPD e comercial | modelo separado e testes especificos de previa/impressao/envio |
| Catalogo alterar orcamento antigo | perda de rastreabilidade | snapshot imutavel no orcamento/versao |
| Formula comercial indefinida | divergencia de valores | bloquear implementacao definitiva ate aprovacao da regra |
| Uso de dados reais em teste | risco LGPD | usar dados ficticios e ambiente segregado |
| Dependencia de Blaze/Storage nao aprovada | bloqueio de recursos | manter MVP sem Storage, anexos e PDF persistido |
| Copia acidental do app antigo | contaminacao do projeto | usar prints apenas como referencia visual/funcional |

## Ordem recomendada de implementacao

**Pre-condicao:** aprovar formalmente este plano, stack, estrategia de testes, campos minimos, permissoes, status, numeracao e criterios de aceite.

1. Criar ADRs de stack, dados, autorizacao, numeracao e versionamento.
2. Criar scaffold minimo aprovado, sem regra de negocio alem da fundacao tecnica.
3. Configurar TypeScript strict, lint, testes e CI.
4. Modelar dominio de acesso/autorizacao com testes.
5. Modelar dominio de clientes com validacao de CPF/CNPJ, minimizacao e deduplicacao.
6. Modelar dominio de catalogo tecnico minimo e snapshots.
7. Modelar dominio de orcamentos, valores em centavos e maquina de estados.
8. Criar testes de rules/autorizacao antes de abrir qualquer acesso.
9. Implementar autenticacao Google e bloqueio por usuario interno autorizado.
10. Implementar cadastro e busca de clientes.
11. Implementar rascunho de orcamento vinculado a cliente e consultor.
12. Implementar etapa Veiculo com catalogo publicado e ajustes locais permitidos.
13. Implementar etapa Pagamento com valores manuais e validacoes aprovadas.
14. Implementar Revisao/Previa A4 sem conteudo interno.
15. Implementar Gestao de Orcamentos com busca, filtros e acoes por status/permissao.
16. Implementar auditoria de eventos e transicoes.
17. Implementar impressao A4 pelo navegador.
18. Homologar com dados ficticios/controlados, perfis reais e checklist LGPD/seguranca.

## Criterios de aceite do Modulo 1

**Recomendacao tecnica:** considerar o Modulo 1 concluido quando todos os itens abaixo estiverem aprovados:

1. Usuario autenticado pelo Google so acessa o sistema se estiver autorizado, ativo e com permissao aplicavel.
2. Usuario nao autorizado recebe bloqueio sem acesso a dados internos.
3. Cliente pode ser buscado antes do cadastro por CPF/CNPJ normalizado.
4. Sistema impede duplicidade logica de cliente conforme regra aprovada.
5. Cliente registra criacao, atualizacao e responsaveis.
6. Orcamento nasce vinculado a cliente e consultor.
7. Wizard de quatro etapas funciona com salvamento de rascunho conforme regra aprovada.
8. Catalogo tecnico minimo publicado alimenta veiculo, itens de serie e opcionais.
9. Alteracao local de item no orcamento nao muda catalogo padrao.
10. Valores comerciais sao informados manualmente e armazenados em centavos.
11. Orcamento incompleto nao pode ser enviado nem convertido.
12. Orcamento vencido nao pode ser convertido sem nova validade aprovada.
13. Transicoes de status respeitam permissao, completude e validade.
14. Toda transicao relevante registra ator, data e acao.
15. Previa/impressao A4 mostra somente conteudo publico.
16. Observacoes internas nao aparecem na previa, impressao ou envio.
17. Busca e gestao de orcamentos funcionam por numero, cliente, CPF/CNPJ, veiculo e status conforme escopo de permissao.
18. Testes unitarios, integracao, rules e fluxos criticos passam.
19. Nenhum `.env`, credencial, chave, `firebaseConfig` publico ou dado pessoal real foi versionado.
20. Homologacao registra aceite de negocio, tecnico, seguranca/LGPD e responsaveis.

## Duvidas criticas antes da implementacao

1. Quais campos sao obrigatorios para criar cliente, salvar rascunho, enviar orcamento e converter?
2. O piloto atendera pessoa fisica, pessoa juridica ou ambos?
3. RG, endereco e codigo do cliente entram no MVP como obrigatorios, opcionais ou fora do primeiro incremento?
4. Qual e a regra oficial de numeracao do orcamento?
5. `Enviado ao cliente` e `Aguardando retorno` serao estados distintos?
6. Quem pode editar, enviar, cancelar, reabrir, aceitar, recusar, expirar e converter em cada status?
7. Como desconto, entrada, valor final e financiamento se relacionam?
8. Quais condicoes comerciais exigem aprovacao gerencial?
9. Qual evento/evidencia marca envio, aceite e recusa?
10. Consultor pode remover/editar item de serie ou apenas adicionar ajuste local?
11. Opcionais/acessorios terao preco obrigatorio, opcional ou status sob consulta?
12. Quem revisa, aprova e publica o catalogo tecnico minimo?
13. Gerente ve todos os consultores ou somente sua equipe?
14. Havera ambientes Firebase separados para desenvolvimento, homologacao e producao?
15. Quem sera o responsavel por LGPD, retencao, incidentes e uso de dados reais em homologacao?

## Recomendacao de aprovacao

**Recomendacao tecnica:** este plano pode ser aprovado para commit como documento de preparacao tecnica se o objetivo for registrar o caminho de implementacao e as decisoes pendentes.

**Restricao:** a aprovacao deste plano nao deve ser interpretada como aprovacao para iniciar scaffold, instalar dependencias, configurar Firebase SDK, criar telas, criar rotas, criar componentes, criar colecoes reais, alterar Firebase Rules, ativar Blaze/Storage, commitar ou fazer push sem autorizacao explicita posterior.

## Atualização aprovada - decisões MVP

Documento consolidado: `docs/17_DECISOES_MVP_MODULO_1.md`.

**Confirmado pelo usuário:** cliente exige nome completo, e-mail, telefone/celular e CPF/CNPJ para salvar cadastro inicial.

**Confirmado pelo usuário:** endereço não é obrigatório para salvar cadastro inicial e pode ser preenchido depois ou durante o orçamento.

**Confirmado pelo usuário:** orçamento do MVP exige cliente vinculado, modelo, versão, motorização, câmbio/transmissão, ano/modelo, cor quando disponível ou informada manualmente, valor de tabela, desconto mesmo que zero, entrada mesmo que zero, valor final faturado, data de emissão e validade da proposta.

**Confirmado pelo usuário:** opcionais/acessórios e financiamento/parcelamento não são obrigatórios para gerar orçamento no MVP.

**Confirmado pelo usuário:** padrão inicial de numeração: `VN-AAAA-0001`, por exemplo `VN-2026-0001`.

**Confirmado pelo usuário:** áreas comerciais: `VN` Venda de Novos, `VD` Venda Direta e `VS` Venda de Seminovos.

**Confirmado pelo usuário:** consultores/vendedores e gerente podem criar orçamento.

**Confirmado pelo usuário:** cada orçamento registra área comercial, consultor responsável, gerente/gestão responsável, data de criação e usuário criador.

**Confirmado pelo usuário:** consultor edita e converte seus próprios orçamentos, respeitando status e permissões.

**Confirmado pelo usuário:** gerente edita e converte orçamentos dentro da sua gerência.

**Regra prevista:** gerente VN/VD atua sobre `VN` e `VD`; gerente VS atua sobre `VS`; administrador atua sobre todos se previsto no perfil.

**Confirmado pelo usuário:** desconto comercial precisa de aprovação do gerente.

**Regra prevista para o MVP:** desconto maior que zero exige aprovação gerencial antes do envio ao cliente ou antes da conversão.

**Confirmado pelo usuário:** o MVP deve gerar PDF A4 real, permitir impressão a partir do PDF e prever envio por WhatsApp.

**Confirmado pelo usuário:** catálogo inicial será cadastrado manualmente no sistema após análise apoiada por IA e revisão humana.

**Necessita validação:** sequência por ano ou área, momento da aprovação de desconto, limite/percentual, evidência de envio/aceite, status oficiais de aprovação e solução técnica de PDF/WhatsApp.
