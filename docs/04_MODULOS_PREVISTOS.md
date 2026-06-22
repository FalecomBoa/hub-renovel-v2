# Módulos Previstos

## Objetivo do documento

Organizar módulos por horizonte de entrega e impedir expansão acidental do escopo inicial.

## Informações confirmadas

- **Confirmado pelo usuário:** prioridade inicial: Cadastro de Cliente, Novo Orçamento e Gestão de Orçamentos.
- **Confirmado pelo usuário:** a fase atual é de Documentação SPEC Driven, sem implementação funcional.
- **Confirmado pelo usuário:** o Módulo Funcional 1 é Cadastro de Cliente + Geração de Orçamento.
- **Confirmado pelo usuário:** identidade, autenticação e autorização são capacidades transversais do sistema, não um módulo funcional.
- **Confirmado pelo usuário:** módulos futuros incluem Processos de Venda, Documentos, Tutoriais, Arquivos Úteis, Usuários, Catálogo e Administração.
- **Confirmado pelo usuário:** autorização de pagamento via cartão é uma evolução futura.

## Hipóteses técnicas

- **Hipótese técnica:** Auditoria será uma capacidade transversal do sistema.
- **Hipótese técnica:** Catálogo terá um recorte mínimo antes do orçamento, mesmo que sua administração completa venha depois.

## Regras previstas

| Horizonte | Capacidade ou módulo | Resultado esperado |
| --- | --- | --- |
| Transversal | Identidade, autenticação e autorização | usuário autenticado e autorizado |
| Módulo Funcional 1 | Cadastro de Cliente | cliente reutilizável e sem duplicidade |
| Módulo Funcional 1 | Novo Orçamento | rascunho em quatro etapas |
| Módulo Funcional 1 | Gestão de Orçamentos | busca, filtros e ações permitidas |
| Apoio ao Módulo Funcional 1 | Catálogo mínimo | seleção técnica revisada de veículo/itens |
| Futuro | Processo de Venda | continuidade do orçamento convertido |
| Futuro | Documentos | geração e histórico de documentos |
| Futuro | Pagamento via Cartão | autorização gerencial documentada |
| Futuro | Administração/Usuários | gestão operacional e de acesso |
| Futuro | Tutoriais/Arquivos úteis | conteúdo interno de apoio |

- **Fora do escopo da fase documental atual:** implementação de qualquer módulo.
- **Pendente de aprovação:** anexos e Storage.

## Pontos pendentes

- **Necessita validação:** limite exato do catálogo mínimo.
- **Necessita validação:** conteúdo do primeiro processo de venda.
- **Necessita validação:** prioridade relativa dos módulos futuros.

## Perguntas de validação

1. O catálogo mínimo será administrável no piloto ou carregado por processo controlado?
2. A conversão encerra o módulo 1 ou deve criar um processo consultável?
3. Dashboard é necessário no piloto ou pode aguardar dados reais?

## Próximos passos

1. Congelar o escopo do módulo 1.
2. Definir dependências mínimas entre Cliente, Catálogo e Orçamento.
3. Manter módulos futuros apenas como contexto até nova aprovação.
