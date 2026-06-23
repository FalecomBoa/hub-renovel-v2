# Hub Renovel V2

## Objetivo do documento

Apresentar o projeto, seu estado atual e o mapa da documentação que orientará a implementação futura.

## Informações confirmadas

- **Confirmado pelo usuário:** o Hub Renovel V2 será um sistema interno para fluxos operacionais da concessionária Renovel.
- **Confirmado pelo usuário:** a primeira entrega funcional priorizará cadastro centralizado de cliente e orçamento comercial.
- **Confirmado pelo usuário:** esta fase produz somente documentação SPEC Driven.
- **Confirmado pelo usuário:** Firebase Authentication com Google e Firestore já existem no projeto Firebase Hub Renovel V2; as regras estão fechadas.

### Documentação

| Arquivo | Finalidade |
| --- | --- |
| `docs/00_CONTEXTO_PROJETO.md` | contexto, escopo e limites |
| `docs/01_SPEC_MASTER.md` | visão consolidada do produto |
| `docs/02_REGRAS_DE_NEGOCIO_DRAFT.md` | regras em elaboração |
| `docs/03_PERFIS_E_PERMISSOES.md` | perfis e matriz preliminar |
| `docs/04_MODULOS_PREVISTOS.md` | módulos atuais e futuros |
| `docs/05_FLUXOS_PREVISTOS.md` | jornadas operacionais |
| `docs/06_ARQUITETURA_PROPOSTA.md` | hipótese de arquitetura |
| `docs/07_BACKLOG_INICIAL.md` | backlog priorizado |
| `docs/08_DECISOES_PENDENTES.md` | decisões e perguntas abertas |
| `docs/09_PLANO_DE_EXECUCAO.md` | sequência de entrega |
| `docs/10_MODULO_ORCAMENTO_SPEC.md` | spec do orçamento |
| `docs/11_CATALOGO_VEICULOS_SPEC.md` | spec do catálogo |
| `docs/12_CADASTRO_CLIENTE_SPEC.md` | spec do cliente |
| `docs/13_SEGURANCA_E_LGPD.md` | segurança e privacidade |
| `docs/14_FIREBASE_SETUP_STATUS.md` | estado do Firebase |
| `docs/15_REFERENCIA_VISUAL_GOOGLE_AI_STUDIO.md` | referência visual e funcional do protótipo antigo |
| `docs/16_PLANO_IMPLEMENTACAO_MODULO_1.md` | plano técnico para implementação futura do módulo 1 |

## Hipóteses técnicas

- **Hipótese técnica:** frontend responsivo, com prioridade para desktop, em React + TypeScript + Vite ou equivalente.
- **Hipótese técnica:** dados estruturados no Firestore e, após aprovação, arquivos no Cloud Storage.

## Regras previstas

- **Regra prevista:** autenticação Google não concede acesso sem autorização interna.
- **Regra prevista:** orçamento parte de cliente existente ou recém-cadastrado.
- **Regra prevista:** valores comerciais são informados manualmente pelo consultor.
- **Fora do escopo da fase 1:** telas, rotas, SDK, uploads, envio real, PDF definitivo e extração automática de catálogos.

## Pontos pendentes

- **Necessita validação:** stack final, campos obrigatórios, perfis, permissões, aceite, envio e numeração do orçamento.
- **Pendente de aprovação:** Blaze, Storage e armazenamento de anexos.

## Perguntas de validação

1. Quais decisões de negócio são bloqueadoras para o primeiro incremento?
2. Quem será o responsável por aprovar catálogo, permissões e condições comerciais?
3. Qual será o critério de sucesso do primeiro piloto interno?

## Próximos passos

1. Revisar e aprovar a documentação desta fase.
2. Responder às decisões prioritárias.
3. Elaborar o plano técnico detalhado somente após validação da spec.
