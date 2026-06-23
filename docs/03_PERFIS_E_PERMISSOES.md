# Perfis e Permissões

## Objetivo do documento

Descrever atores e uma matriz preliminar de acesso baseada em menor privilégio.

## Informações confirmadas

- **Confirmado pelo usuário:** autenticação Google isoladamente não libera acesso.
- **Confirmado pelo usuário:** acesso depende de e-mail/domínio permitido, cadastro interno, perfil e permissões.
- **Confirmado pelo usuário:** perfis previstos são administrador, diretor, gerente, financeiro/RH, vendedor/consultor e colaborador.

## Hipóteses técnicas

- **Hipótese técnica:** permissões explícitas complementarão perfis para evitar rigidez excessiva.
- **Hipótese técnica:** escopo de equipe/unidade limitará consultas de gerente e consultor.
- **Hipótese técnica:** negar será o padrão quando perfil ou permissão estiver ausente.

## Regras previstas

Legenda: `P` previsto; `V` necessita validação; `-` não previsto inicialmente.

| Capacidade | Admin | Diretor | Gerente | Financeiro/RH | Consultor | Colaborador |
| --- | --- | --- | --- | --- | --- | --- |
| Gerenciar usuários/permissões | P | V | - | - | - | - |
| Gerenciar catálogo padrão | P | V | V | - | - | - |
| Criar cliente/orçamento | P | V | P | - | P | V |
| Ver orçamento próprio | P | P | P | V | P | V |
| Ver orçamento da equipe | P | P | P | V | V | - |
| Aprovar condição comercial | P | V | V | - | - | - |
| Enviar orçamento | P | V | P | - | V | - |
| Converter em processo | P | V | V | - | V | - |
| Ver observação interna | P | V | P | V | V | - |
| Ver logs de auditoria | P | V | V | - | - | - |

- **Regra prevista:** permissões são verificadas por ação e recurso.
- **Regra prevista:** menus ocultos não substituem autorização de dados.

## Pontos pendentes

- **Necessita validação:** nomes oficiais dos perfis e acúmulo de perfis.
- **Necessita validação:** visibilidade por equipe/unidade e propriedade do registro.
- **Necessita validação:** quem envia, aprova desconto e converte.

## Perguntas de validação

1. Gerente vê todos os consultores ou somente sua equipe?
2. Consultor pode ver ou editar orçamento de outro consultor?
3. Permissões serão fixas por perfil ou configuráveis por usuário?
4. Quem administra a lista de usuários autorizados?

## Próximos passos

1. Validar atores e matriz com direção e gestão.
2. Definir escopos de unidade/equipe/propriedade.
3. Converter capacidades aprovadas em política de autorização testável.

## Decisões MVP de perfis e gerências

- **Confirmado pelo usuário:** consultores/vendedores e gerente podem criar orçamento.
- **Confirmado pelo usuário:** consultor pode editar os orçamentos que ele mesmo criou, respeitando regras de status.
- **Confirmado pelo usuário:** gerente pode editar todos os orçamentos dentro da sua gerência.
- **Confirmado pelo usuário:** consultor pode converter seus próprios orçamentos em **Converter em Processo de Venda**.
- **Confirmado pelo usuário:** gerente pode converter todos os orçamentos dentro da sua gerência.
- **Regra prevista:** gerente VN/VD pode atuar sobre orçamentos de `VN` e `VD`.
- **Regra prevista:** gerente VS pode atuar sobre orçamentos de `VS`.
- **Regra prevista:** administrador pode atuar sobre todos os orçamentos, se previsto no perfil aprovado.
- **Confirmado pelo usuário:** desconto comercial precisa de aprovação do gerente.
- **Necessita validação:** detalhar usuários reais, escopo formal de cada gerência, perfil administrador e momento exato da aprovação de desconto.
