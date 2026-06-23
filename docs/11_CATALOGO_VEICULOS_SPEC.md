# Catálogo de Veículos - SPEC

## Objetivo do documento

Especificar uma base técnica confiável de veículos, itens de série, opcionais e acessórios para apoiar orçamentos.

## Informações confirmadas

- **Confirmado pelo usuário:** catálogos atualizados serão fornecidos pelo responsável do projeto.
- **Confirmado pelo usuário:** extração pode ser assistida por IA/Codex ou manual, sempre com revisão humana antes da base oficial.
- **Confirmado pelo usuário:** itens padrão serão carregados conforme modelo, versão e ano/modelo, quando aplicável.
- **Confirmado pelo usuário:** usuários autorizados poderão editar o orçamento específico e administradores poderão editar a base padrão.
- **Referência visual do app antigo:** upload e extração automática existiam, mas foram instáveis.
- **Fora do escopo da fase 1:** extração automática dentro do app.

## Hipóteses técnicas

- **Hipótese técnica:** catálogo terá versões publicadas e rascunhos de revisão.
- **Hipótese técnica:** orçamento copiará um snapshot do catálogo para não mudar retroativamente.
- **Hipótese técnica:** importação futura será processo administrativo separado da experiência do consultor.

## Regras previstas

### Entidades conceituais

- Modelo, versão, ano/modelo, motorização, transmissão e cores compatíveis.
- Item de série com categoria, descrição e ordem de exibição.
- Opcional/acessório com descrição, observação e tratamento comercial.
- Versão de catálogo com origem, revisor, validade e histórico.

### Governança

1. Receber fonte oficial identificada.
2. Extrair dados fora do fluxo operacional, manualmente ou com assistência.
3. Revisar diferenças e corrigir ambiguidades.
4. Aprovar e publicar uma versão.
5. Carregar apenas versão publicada no novo orçamento.
6. Auditar mudanças e permitir restaurar padrão.

- **Regra prevista:** edição no orçamento específico não altera a base padrão.
- **Regra prevista:** alteração da base não modifica orçamentos existentes.
- **Regra prevista:** preço final do veículo continua manual e comercial.
- **Regra prevista:** opcional pode ser incluído, sob consulta ou com valor informado.
- **Regra prevista:** opcionais manuais ficam vinculados somente ao orçamento.

## Pontos pendentes

- **Necessita validação:** quem revisa, aprova, publica e restaura versões.
- **Necessita validação:** se consultor pode remover item padrão no orçamento.
- **Necessita validação:** estrutura de compatibilidade de cor/opcional/ano.
- **Necessita validação:** preço de opcional obrigatório, opcional ou sob consulta.
- **Necessita validação:** política de vigência e descontinuação.

## Perguntas de validação

1. Qual é a fonte oficial e quem responde pela aprovação do catálogo?
2. Consultor pode editar descrição ou apenas incluir/remover itens no orçamento?
3. O orçamento deve registrar a versão exata do catálogo usada?
4. Como tratar versões e opcionais indisponíveis ou descontinuados?

## Próximos passos

1. Obter um catálogo representativo e validar o modelo conceitual.
2. Definir workflow de revisão/publicação e permissões.
3. Especificar catálogo mínimo necessário ao primeiro piloto.

## Decisões MVP de catálogo inicial

**Confirmado pelo usuário:** o catálogo inicial será cadastrado manualmente no sistema.

**Processo previsto para o MVP:**

1. O responsável do projeto fornecerá os catálogos atualizados.
2. Os catálogos serão analisados com apoio de IA.
3. Serão extraídos itens de fábrica e opcionais.
4. Os dados extraídos serão revisados.
5. Depois serão cadastrados no sistema como base técnica padrão.

**Regra prevista:** dados extraídos com apoio de IA só entram na base técnica padrão após revisão humana.

**Fora do MVP:** extração automática de catálogo dentro do app.

**Necessita validação:** quem revisa, aprova e publica a base manual no sistema.
