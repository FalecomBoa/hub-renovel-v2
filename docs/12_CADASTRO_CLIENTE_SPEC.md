# Cadastro de Cliente - SPEC

## Objetivo do documento

Especificar o cadastro central reutilizável que dará origem a orçamentos, documentos e processos futuros.

## Informações confirmadas

- **Confirmado pelo usuário:** cliente pode ter vários orçamentos e, futuramente, vários documentos.
- **Confirmado pelo usuário:** CPF/CNPJ deve ajudar a evitar duplicidade.
- **Confirmado pelo usuário:** criação, atualização e usuário responsável devem ser registrados.
- **Confirmado pelo usuário:** campos previstos incluem nome, CPF/CNPJ, RG quando necessário, contatos, código, endereço e observações internas.

## Hipóteses técnicas

- **Hipótese técnica:** documento será normalizado para busca e unicidade lógica.
- **Hipótese técnica:** CPF e CNPJ compartilharão uma estrutura com tipo de pessoa derivado/validado.
- **Hipótese técnica:** alterações relevantes poderão gerar histórico sem duplicar dados pessoais desnecessários.
- **Hipótese técnica:** busca inicial priorizará CPF/CNPJ e também aceitará nome e contato conforme permissão.
- **Hipótese de negócio (necessita validação):** o cadastro poderá diferenciar pessoa física e pessoa jurídica, com campos específicos para cada tipo.

## Regras previstas

### Campos conceituais

| Grupo | Campos previstos | Estado |
| --- | --- | --- |
| Identificação | nome completo, CPF/CNPJ | Confirmado pelo usuário |
| Pessoa jurídica | razão social | Necessita validação |
| Complementar | RG, código do cliente | Necessita validação |
| Contato | e-mail, telefone/WhatsApp | Regra prevista |
| Endereço | CEP, logradouro, número, complemento, bairro, cidade, UF | Necessita validação |
| Interno | observações internas | Regra prevista |
| Auditoria | criado/atualizado em e por quem | Regra prevista |

- **Regra prevista:** verificar cadastro existente antes de criar.
- **Regra prevista:** validar formato e dígitos de CPF/CNPJ, sem assumir que isso comprova identidade.
- **Regra prevista:** tratar concorrência para impedir duplicidade lógica.
- **Regra prevista:** restringir observações internas e evitar dados excessivos.
- **Regra prevista:** não usar dados reais de clientes em desenvolvimento/testes sem base e controles aprovados.

## Pontos pendentes

- **Necessita validação:** se o piloto atenderá pessoas físicas e jurídicas e quais campos serão obrigatórios para cada tipo.
- **Necessita validação:** RG e endereço no primeiro orçamento.
- **Necessita validação:** duplicidades existentes, mesclagem e correção de CPF/CNPJ.
- **Necessita validação:** integração futura para código do cliente.
- **Necessita validação:** base legal, retenção, acesso e atendimento de direitos LGPD.

## Perguntas de validação

1. O módulo atenderá pessoa física e jurídica desde o piloto?
2. Quais campos são mínimos para criar cliente e quais são exigidos antes do envio?
3. Quem pode editar CPF/CNPJ e como corrigir cadastro duplicado?
4. O código do cliente é manual, externo ou dispensável inicialmente?
5. Qual política autoriza observações internas sobre clientes?

## Próximos passos

1. Validar campos e minimização com negócio e responsável LGPD.
2. Definir regras de deduplicação, correção e auditoria.
3. Criar critérios de aceite para cadastro, busca e vínculo ao orçamento.

## Decisões MVP de cadastro de cliente

**Confirmado pelo usuário:** os campos obrigatórios para salvar o cadastro inicial do cliente no MVP são:

- nome completo;
- e-mail;
- telefone/celular;
- CPF/CNPJ.

**Confirmado pelo usuário:** campos de endereço não são obrigatórios para salvar o cadastro inicial do cliente:

- CEP;
- rua/logradouro;
- número;
- complemento;
- bairro;
- cidade;
- UF.

**Regra prevista:** endereço pode ser preenchido depois ou durante a criação do orçamento, caso o consultor tenha todos os dados.

**Necessita validação:** RG, código do cliente, pessoa física/pessoa jurídica, regras específicas para CNPJ, correção de CPF/CNPJ e política LGPD continuam pendentes.
