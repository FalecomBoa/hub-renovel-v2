# Backlog Inicial

## Objetivo do documento

Organizar necessidades em ordem de descoberta e entrega, sem autorizar desenvolvimento nesta fase.

## Informações confirmadas

- **Confirmado pelo usuário:** Cadastro de Cliente + Geração de Orçamento é o primeiro módulo.
- **Confirmado pelo usuário:** gestão de orçamentos e catálogo técnico mínimo apoiam o fluxo inicial.
- **Confirmado pelo usuário:** processos, documentos e financeiro são evoluções posteriores.

## Hipóteses técnicas

- **Hipótese técnica:** itens devem ser refinados em histórias pequenas, testáveis e verticais.
- **Hipótese técnica:** segurança, autorização e auditoria entram desde o primeiro incremento funcional.

## Regras previstas

### P0 - Descoberta bloqueadora

- Validar campos obrigatórios do cliente e orçamento.
- Validar perfis, permissões e escopo de equipe.
- Validar status, transições, edição e versionamento.
- Validar numeração do orçamento.
- Validar envio, aceite e conversão.
- Aprovar stack, ambientes e estratégia de testes.

### P1 - Fundação futura do módulo 1

- Acesso Google com autorização interna.
- Cadastro, busca e prevenção de duplicidade de cliente.
- Rascunho de orçamento vinculado a cliente e consultor.
- Etapas Veículo, Pagamento e Revisão.
- Catálogo técnico mínimo revisado.
- Gestão de orçamentos com busca e filtros.
- Auditoria de ações e status.

### P2 - Saídas e governança

- Prévia de impressão A4.
- Envio pelo canal aprovado.
- Versionamento após envio.
- Aprovação comercial, se confirmada.
- Conversão em processo de venda.

### P3 - Evoluções

- Processo de Venda completo.
- Documentos e autorização de pagamento via cartão.
- Storage e anexos após aprovação.
- Dashboard, relatórios, tutoriais e arquivos úteis.

- **Fora do escopo da fase 1:** execução dos itens P1-P3.

## Pontos pendentes

- **Necessita validação:** critérios de aceite e tamanho do piloto.
- **Necessita validação:** dependência entre catálogo administrável e primeiro orçamento.
- **Pendente de aprovação:** capacidades que exigem Blaze.

## Perguntas de validação

1. Quais itens P0 podem ser decididos pela equipe e quais exigem diretor?
2. A impressão A4 é obrigatória no primeiro piloto?
3. A conversão precisa criar algo no piloto ou apenas registrar o status?

## Próximos passos

1. Resolver P0 e registrar decisões.
2. Definir critérios de aceite das primeiras histórias P1.
3. Planejar incrementos somente após aprovação formal da spec.

## Decisões MVP que reduzem descoberta P0

- **Confirmado pelo usuário:** campos obrigatórios iniciais do cliente: nome completo, e-mail, telefone/celular e CPF/CNPJ.
- **Confirmado pelo usuário:** campos de endereço não são obrigatórios para salvar o cliente no MVP.
- **Confirmado pelo usuário:** campos principais obrigatórios para gerar orçamento foram definidos como referência inicial do MVP.
- **Confirmado pelo usuário:** padrão inicial de numeração: `VN-AAAA-0001`.
- **Confirmado pelo usuário:** áreas comerciais: `VN`, `VD` e `VS`.
- **Confirmado pelo usuário:** consultores/vendedores e gerente podem criar orçamento.
- **Confirmado pelo usuário:** desconto comercial precisa de aprovação gerencial.
- **Confirmado pelo usuário:** PDF A4 real e envio por WhatsApp entram no MVP.
- **Confirmado pelo usuário:** catálogo inicial será cadastrado manualmente no sistema após análise apoiada por IA e revisão humana.

### P0 remanescente após decisões MVP

- **Necessita validação:** sequência única por ano ou separada por área.
- **Necessita validação:** momento da aprovação gerencial de desconto.
- **Necessita validação:** evidência de envio, aceite e recusa.
- **Necessita validação:** implementação técnica do PDF A4 e envio por WhatsApp.
- **Necessita validação:** escopo final de gerências e administrador.
