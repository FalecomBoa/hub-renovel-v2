# Segurança e LGPD

## Objetivo do documento

Definir princípios e riscos para proteger dados pessoais, comerciais e operacionais desde o desenho.

## Informações confirmadas

- **Confirmado pelo usuário:** o sistema tratará CPF/CNPJ, contatos e informações comerciais.
- **Confirmado pelo usuário:** autenticação Google é obrigatória, mas insuficiente para autorização.
- **Confirmado pelo usuário:** Firestore está fechado por padrão.
- **Confirmado pelo usuário:** credenciais, chaves, `firebaseConfig` público e dados sensíveis não podem ser versionados.
- **Confirmado pelo usuário:** documentos reais não serão armazenados no Firestore; Storage depende de aprovação.

## Hipóteses técnicas

- **Hipótese técnica:** defesa em profundidade combinará autenticação, cadastro ativo, perfil, permissão, escopo e regras de dados.
- **Hipótese técnica:** eventos de auditoria terão minimização, proteção contra alteração e retenção definida.
- **Hipótese técnica:** ambientes e dados de teste serão segregados e usarão dados fictícios.

## Regras previstas

### Controles mínimos

- **Regra prevista:** negar por padrão e aplicar menor privilégio.
- **Regra prevista:** desabilitar acesso de usuário inativo mesmo com sessão Google válida.
- **Regra prevista:** proteger consultas e registros por perfil, equipe e propriedade quando aplicável.
- **Regra prevista:** não confiar em controles exclusivamente visuais.
- **Regra prevista:** registrar ações relevantes sem incluir tokens, segredos ou conteúdo pessoal excessivo.
- **Regra prevista:** usar `.env.local` no desenvolvimento futuro e nunca versioná-lo.
- **Regra prevista:** revisar regras Firestore por cenários positivos e negativos antes de qualquer liberação.

### LGPD por desenho

- Minimização: coletar somente campos necessários ao propósito aprovado.
- Finalidade: documentar uso de cadastro, orçamento e processos futuros.
- Acesso: restringir e auditar consultas e alterações relevantes.
- Qualidade: permitir correção controlada e rastreável.
- Retenção: definir prazos e descarte antes de armazenar dados reais.
- Direitos: definir canal e procedimento para solicitações do titular.
- Incidentes: definir responsável, contenção, evidências e comunicação.

### Riscos iniciais

| Risco | Controle previsto | Estado |
| --- | --- | --- |
| Conta Google externa obtém acesso | allowlist + usuário ativo + perfil | Necessita validação |
| Consultor acessa dados fora do escopo | regras por recurso/equipe | Necessita validação |
| Observação interna vaza na proposta | modelo separado + teste de saída | Regra prevista |
| Credencial entra no Git | `.gitignore`, revisão e secret scanning | Regra prevista |
| Documento binário vai ao Firestore | bloqueio de modelo e revisão | Confirmado pelo usuário |

- **Fora do escopo da fase 1:** implementar controles, Storage, App Check ou monitoramento.

## Pontos pendentes

- **Necessita validação:** controlador, encarregado/DPO e base legal.
- **Necessita validação:** domínio/e-mails autorizados e ciclo de acesso.
- **Necessita validação:** retenção, exclusão, backup e resposta a incidentes.
- **Pendente de aprovação:** App Check, Storage e ferramentas pagas.

## Perguntas de validação

1. Quem é responsável por LGPD e incidentes na Renovel?
2. Quais domínios e exceções de e-mail serão aceitos?
3. Qual é a política para admissão, mudança de função e desligamento?
4. Por quanto tempo clientes, orçamentos e logs devem ser mantidos?
5. Dados reais poderão ser usados em homologação? Sob quais controles?

## Próximos passos

1. Realizar revisão LGPD e de ameaça antes do primeiro dado real.
2. Aprovar matriz de acesso, retenção e resposta a incidentes.
3. Especificar e testar regras de autorização na fase técnica futura.
