# Status do Setup Firebase

## Objetivo do documento

Registrar o estado declarado da infraestrutura Firebase e impedir configurações prematuras ou inseguras.

## Informações confirmadas

| Item | Estado declarado | Classificação |
| --- | --- | --- |
| Projeto Firebase | `Hub Renovel V2` | Confirmado pelo usuário |
| Plano | Spark | Confirmado pelo usuário |
| App web | registrado | Confirmado pelo usuário |
| Authentication | Google ativado | Confirmado pelo usuário |
| Firestore | criado | Confirmado pelo usuário |
| Firestore Rules | `allow read, write: if false;` | Confirmado pelo usuário |
| Storage | não configurado | Confirmado pelo usuário |
| Blaze/Cloud Billing | não ativado | Pendente de aprovação |
| App Check | não configurado | Pendente para etapa futura |

Esta documentação não contém IDs, chaves, `firebaseConfig` ou credenciais.

## Hipóteses técnicas

- **Hipótese técnica:** projetos/ambientes separados reduzirão risco entre desenvolvimento, homologação e produção.
- **Hipótese técnica:** emuladores Firebase poderão apoiar testes locais sem dados reais.
- **Hipótese técnica:** regras serão desenvolvidas e testadas antes de qualquer abertura de acesso.

## Regras previstas

- **Regra prevista:** manter Firestore fechado até autorização e testes aprovados.
- **Regra prevista:** não colocar documentos/binários no Firestore.
- **Regra prevista:** não ativar Storage ou Blaze sem autorização do diretor.
- **Regra prevista:** não registrar segredos no repositório; futura configuração local usará `.env.local` ignorado.
- **Regra prevista:** não considerar `firebaseConfig` um mecanismo de autorização; ainda assim, sua publicação no repositório foi proibida nesta etapa.
- **Fora do escopo da fase 1:** instalar SDK, criar coleções, alterar rules, ativar serviços ou fazer deploy.

## Pontos pendentes

- **Necessita validação:** identificadores técnicos somente no canal seguro apropriado.
- **Necessita validação:** ambientes, região do Firestore e política de backup/recuperação.
- **Necessita validação:** modelo de usuários autorizados e regras por recurso.
- **Pendente de aprovação:** Blaze, Storage e custos associados.

## Perguntas de validação

1. Haverá projetos Firebase separados por ambiente?
2. Qual região foi escolhida para o Firestore e quais requisitos de residência existem?
3. Quem pode alterar configuração, rules e usuários autorizados?
4. Qual orçamento e alerta de custo serão exigidos antes do Blaze?
5. Quando App Check entrará no plano de segurança?

## Próximos passos

1. Manter infraestrutura sem mudanças durante a validação da spec.
2. Registrar decisões de ambiente, autorização, região e custos.
3. Planejar setup técnico separado, revisado e aprovado antes da execução.
