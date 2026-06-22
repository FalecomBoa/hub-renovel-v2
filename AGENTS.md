# Orientações para agentes - Hub Renovel V2

## Objetivo do documento

Definir limites de atuação para qualquer agente que trabalhe neste repositório e preservar o desenvolvimento SPEC Driven, a segurança e o isolamento do Hub Renovel V2.

## Informações confirmadas

- **Confirmado pelo usuário:** este repositório pertence exclusivamente ao Hub Renovel V2.
- **Confirmado pelo usuário:** o remote oficial é `https://github.com/FalecomBoa/hub-renovel-v2.git`.
- **Confirmado pelo usuário:** o produto é um sistema interno da Renovel; o primeiro módulo é Cadastro de Cliente + Geração de Orçamento.
- **Confirmado pelo usuário:** código do app antigo do Google AI Studio e de outros projetos não pode ser importado.

## Hipóteses técnicas

- **Hipótese técnica:** React, TypeScript e Vite são candidatos para o frontend.
- **Hipótese técnica:** Firebase Authentication e Firestore formarão a infraestrutura inicial.
- **Hipótese técnica:** testes automatizados, lint e validação de tipos serão definidos antes do primeiro código funcional.

## Regras previstas

- **Regra prevista:** ler as specs aplicáveis antes de alterar comportamento.
- **Regra prevista:** classificar novas decisões como confirmado, referência visual, hipótese, regra prevista, necessita validação, pendente de aprovação ou fora do escopo.
- **Regra prevista:** não versionar `.env`, credenciais, chaves, dados pessoais reais ou `firebaseConfig` público.
- **Regra prevista:** não executar `pull`, importar ou copiar código de outro projeto.
- **Regra prevista:** não instalar dependências, configurar Firebase ou criar código funcional sem aprovação de uma fase de implementação.
- **Regra prevista:** não fazer commit ou push sem autorização explícita do usuário.
- **Regra prevista:** manter regras de Firestore fechadas por padrão e aplicar menor privilégio.

## Pontos pendentes

- **Necessita validação:** stack final, estratégia de testes e padrão de organização do código.
- **Necessita validação:** processo formal para aprovar mudanças de spec.
- **Pendente de aprovação:** Blaze, Cloud Storage e recursos com cobrança.

## Perguntas de validação

1. Qual stack frontend será aprovada após a fase de especificação?
2. Quem aprova alterações em regras de negócio e permissões?
3. Qual fluxo de revisão e aceite deverá preceder cada implementação?

## Próximos passos

1. Revisar `docs/01_SPEC_MASTER.md` e as specs do módulo 1.
2. Resolver decisões bloqueadoras em `docs/08_DECISOES_PENDENTES.md`.
3. Obter aprovação explícita antes de iniciar scaffold, dependências, código, commit ou push.
