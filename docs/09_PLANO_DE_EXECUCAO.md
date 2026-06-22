# Plano de Execução

## Objetivo do documento

Definir uma sequência de trabalho segura e incremental após a aprovação da documentação, sem iniciar implementação nesta rodada.

## Informações confirmadas

- **Confirmado pelo usuário:** documentação precede desenvolvimento funcional.
- **Confirmado pelo usuário:** o módulo 1 prioriza cliente, orçamento e gestão de orçamentos.
- **Confirmado pelo usuário:** o código antigo do Google AI Studio não deve ser usado como base da nova versão.
- **Confirmado pelo usuário:** a extração automática de catálogo não entra na fase inicial.
- **Pendente de aprovação:** upload, anexos e Cloud Storage são evolução futura, condicionada à ativação do Blaze/Cloud Billing e à aprovação do diretor.

## Hipóteses técnicas

- **Hipótese técnica:** execução futura seguirá especificação, ADRs, testes e incrementos verticais.
- **Hipótese técnica:** cada etapa exigirá revisão de segurança e aceite de negócio proporcional ao risco.

## Regras previstas

### Fase A - Validação da spec

1. Revisar documentos com negócio, gestão, técnico e LGPD.
2. Resolver decisões bloqueadoras e registrar responsáveis.
3. Congelar critérios de aceite do primeiro incremento.

### Fase B - Fundação técnica futura

1. Aprovar stack, padrões, ambientes e estratégia de testes.
2. Criar scaffold mínimo sem funcionalidades de negócio.
3. Configurar qualidade, CI e gestão segura de variáveis.
4. Projetar e testar autorização antes de liberar dados.

### Fase C - Ordem sugerida do módulo 1

1. Identidade autenticada e autorização interna mínima.
2. Cadastro e busca de clientes com deduplicação.
3. Catálogo técnico mínimo validado.
4. Rascunho de orçamento e etapas de edição.
5. Revisão/prévia e gestão de orçamentos.
6. Máquina de estados, auditoria e versionamento.
7. Impressão A4 e envio pelo canal aprovado.
8. Conversão em Processo de Venda conforme definição.

### Fase D - Piloto e estabilização

1. Teste com perfis reais e dados fictícios/controlados.
2. Homologação de regras, segurança e impressão.
3. Correção de riscos críticos e aprovação para produção.

- **Fora do escopo da fase documental atual:** executar as fases B, C e D.

## Pontos pendentes

- **Necessita validação:** ambiente de homologação, participantes e critérios go/no-go.
- **Necessita validação:** estratégia de migração ou ausência de migração.
- **Necessita validação:** cronograma e capacidade da equipe.

## Perguntas de validação

1. Quem aprova a passagem entre as fases A, B, C e D?
2. Quais dados poderão ser usados em homologação?
3. Quais testes e evidências são obrigatórios para o piloto?

## Próximos passos

1. Aprovar esta ordem ou registrar ajustes.
2. Resolver decisões P0 antes da fase B.
3. Produzir plano de implementação detalhado somente após a aprovação da spec.
