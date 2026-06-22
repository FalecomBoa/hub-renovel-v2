# Arquitetura Proposta

## Objetivo do documento

Registrar uma hipótese técnica inicial, sem configurar serviços ou transformar escolhas em decisões irreversíveis.

## Informações confirmadas

- **Confirmado pelo usuário:** Firebase Project `Hub Renovel V2`, app web e Firestore já existem.
- **Confirmado pelo usuário:** Google Authentication está ativado e Firestore nega leitura/escrita por padrão.
- **Confirmado pelo usuário:** Storage não está configurado; Blaze e App Check estão pendentes.
- **Confirmado pelo usuário:** a prioridade de uso é desktop, com interface responsiva.

## Hipóteses técnicas

### Visão lógica

- **Hipótese técnica:** frontend React + TypeScript + Vite ou stack moderna equivalente.
- **Hipótese técnica:** camada de aplicação separará UI, casos de uso e acesso ao Firebase.
- **Hipótese técnica:** Firebase Authentication fornecerá identidade; Firestore Rules e dados de autorização controlarão acesso.
- **Hipótese técnica:** Firestore armazenará dados estruturados; Storage futuro armazenará binários.
- **Hipótese técnica:** auditoria usará eventos próprios, sem guardar segredos ou conteúdo desnecessário.

### Domínios sugeridos

| Domínio | Responsabilidade |
| --- | --- |
| Identidade e Acesso | autenticação, autorização, perfil e escopo |
| Clientes | cadastro central, busca e deduplicação |
| Orçamentos | etapas, valores, status, versões e prévia |
| Catálogo | modelos, versões, itens e opcionais validados |
| Auditoria | eventos relevantes e rastreabilidade |

### Modelo conceitual preliminar

- `users`: autorização, perfil, status e escopo.
- `customers`: dados cadastrais e metadados de auditoria.
- `quotes`: snapshot comercial, vínculo e estado.
- `quoteVersions`: versões emitidas quando a estratégia for aprovada.
- `catalogModels`/`catalogVersions`: base técnica validada.
- `auditEvents`: ator, ação, recurso, data e contexto mínimo.

Todos os nomes e divisões acima são **hipótese técnica** e não representam coleções criadas.

## Regras previstas

- **Regra prevista:** negar acesso por padrão e conceder pelo menor privilégio.
- **Regra prevista:** validar autorização em regras/serviço, além da interface.
- **Regra prevista:** não armazenar documentos no Firestore.
- **Regra prevista:** não expor credenciais ou dados sensíveis em logs.
- **Fora do escopo da fase 1:** SDK, coleções, regras avançadas, deploy, App Check e Storage.

## Pontos pendentes

- **Necessita validação:** stack, hospedagem, ambiente e estratégia de CI.
- **Necessita validação:** modelagem, concorrência e geração sequencial do orçamento.
- **Necessita validação:** necessidade futura de Cloud Functions/backend confiável.
- **Pendente de aprovação:** serviços pagos e armazenamento.

## Perguntas de validação

1. Vite + React + TypeScript será a stack aprovada?
2. Haverá ambientes Firebase separados para desenvolvimento, homologação e produção?
3. A numeração e operações críticas exigirão backend/Cloud Functions?
4. Qual política de retenção será aplicada a auditoria e dados pessoais?

## Próximos passos

1. Fechar requisitos que afetam modelagem e autorização.
2. Elaborar ADRs para stack, dados, numeração e versionamento.
3. Realizar revisão de segurança antes de qualquer configuração.
