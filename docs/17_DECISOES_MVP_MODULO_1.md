# Decisões MVP do Módulo 1 - Cliente e Orçamento

## Objetivo do documento

Registrar decisões reais do MVP do Módulo Funcional 1 do Hub Renovel V2 antes de qualquer implementação funcional.

## Escopo deste registro

**Confirmado pelo usuário:** este documento complementa as specs existentes e orienta o MVP de Cadastro de Cliente + Orçamento.

**Regra prevista:** pontos ainda incertos permanecem classificados como **necessita validação** e não devem ser implementados como regra definitiva sem nova aprovação.

**Fora do escopo desta etapa:** código funcional, dependências, Firebase SDK, telas, rotas, componentes, Firebase Rules, `.gitignore`, commit e push.

## Campos obrigatórios para salvar cliente

**Confirmado pelo usuário:** para salvar o cadastro inicial do cliente, os campos obrigatórios do MVP são:

- nome completo;
- e-mail;
- telefone/celular;
- CPF/CNPJ.

**Confirmado pelo usuário:** os campos de endereço existem no cadastro, mas não são obrigatórios para salvar o cadastro inicial:

- CEP;
- rua/logradouro;
- número;
- complemento;
- bairro;
- cidade;
- UF.

**Regra prevista:** endereço pode ser preenchido depois ou durante a criação do orçamento, caso o consultor tenha todos os dados.

**Necessita validação:** obrigatoriedade de RG, código do cliente, pessoa física/pessoa jurídica e regras específicas para CNPJ continuam pendentes.

## Campos obrigatórios para gerar orçamento

**Confirmado pelo usuário:** para gerar orçamento no MVP, devem ser considerados obrigatórios os campos principais do fluxo de referência:

- cliente vinculado;
- modelo;
- versão;
- motorização;
- câmbio/transmissão;
- ano/modelo;
- cor do veículo, quando disponível ou informada manualmente;
- valor de tabela;
- desconto comercial, mesmo que zero;
- entrada solicitada, mesmo que zero;
- valor final faturado;
- data de emissão;
- validade da proposta.

**Confirmado pelo usuário:** opcionais/acessórios e financiamento/parcelamento não são obrigatórios para gerar orçamento no MVP.

**Necessita validação:** a obrigatoriedade exata dos campos ainda pode ser refinada, mas esta decisão orienta o MVP.

## Numeração do orçamento

**Confirmado pelo usuário:** o padrão inicial de numeração do MVP deve ser `VN-AAAA-0001`.

**Exemplo confirmado:** `VN-2026-0001`.

**Regra prevista:** as áreas comerciais poderão usar prefixos próprios futuramente:

- `VN`: Venda de Novos;
- `VD`: Venda Direta, incluindo PCD, CNPJ, taxista e produtor rural;
- `VS`: Venda de Seminovos.

**Necessita validação:** validar se a sequência será única por ano ou separada por área.

## Áreas comerciais

**Confirmado pelo usuário:** o sistema deve considerar três áreas comerciais:

- `VN` - Venda de Novos;
- `VD` - Venda Direta, incluindo PCD, CNPJ, taxista e produtor rural;
- `VS` - Venda de Seminovos.

**Confirmado pelo usuário:** cada orçamento deve registrar área comercial, consultor responsável, gerente/gestão responsável, data de criação e usuário criador.

## Criação, edição e conversão de orçamento

**Confirmado pelo usuário:** consultores/vendedores e gerente podem criar orçamento.

**Confirmado pelo usuário:** o consultor pode editar os orçamentos que ele mesmo criou, respeitando regras de status.

**Confirmado pelo usuário:** o gerente pode editar todos os orçamentos dentro da sua gerência.

**Regra prevista:** gerente VN/VD pode atuar sobre orçamentos de VN e VD.

**Regra prevista:** gerente VS pode atuar sobre orçamentos de VS.

**Regra prevista:** administrador pode atuar sobre todos, se previsto no perfil.

**Confirmado pelo usuário:** o consultor pode converter seus próprios orçamentos em Processo de Venda.

**Confirmado pelo usuário:** o gerente pode converter todos os orçamentos dentro da sua gerência.

**Regra prevista:** a conversão deve respeitar permissões e status do orçamento.

**Confirmado pelo usuário:** a nomenclatura correta é **Converter em Processo de Venda**.

**Confirmado pelo usuário:** a nomenclatura **Gerar Venda** não deve ser usada.

## Aprovação de desconto

**Confirmado pelo usuário:** desconto comercial precisa de aprovação do gerente.

**Regra prevista para o MVP:** se o desconto comercial for maior que zero, o orçamento deve exigir aprovação gerencial antes de envio ao cliente ou antes de conversão em Processo de Venda.

**Regra prevista:** registrar status ou marcador de aprovação, como:

- aguardando aprovação gerencial;
- aprovado pelo gerente;
- reprovado/ajuste solicitado.

**Necessita validação:** validar se todo desconto exige aprovação ou se haverá limite/percentual.

**Necessita validação:** validar se o gerente aprova antes do envio, antes da conversão ou em ambos os momentos.

## Envio ao cliente

**Confirmado pelo usuário:** o MVP deve prever botão para gerar PDF A4 do orçamento.

**Confirmado pelo usuário:** o MVP deve prever botão para enviar orçamento ao cliente por WhatsApp.

**Regra técnica a validar:** o sistema deve gerar PDF em A4; a forma técnica exata de envio do arquivo pelo WhatsApp precisa ser validada na implementação.

**Possibilidades registradas para validação:**

- gerar PDF e abrir fluxo de envio assistido pelo WhatsApp/Web;
- gerar PDF e mensagem pronta para o consultor enviar;
- integração futura mais automatizada, caso seja tecnicamente e comercialmente viável.

**Necessita validação:** evidência de envio, aceite, recusa e eventual registro jurídico/comercial do retorno do cliente.

## Catálogo inicial

**Confirmado pelo usuário:** o catálogo inicial será cadastrado manualmente no sistema.

**Processo previsto:**

1. O responsável do projeto fornecerá os catálogos atualizados.
2. Os catálogos serão analisados com apoio de IA.
3. Serão extraídos itens de fábrica e opcionais.
4. Os dados extraídos serão revisados.
5. Depois serão cadastrados no sistema como base técnica padrão.

**Regra prevista:** a base técnica padrão só deve ser usada após revisão humana.

**Fora do MVP:** extração automática de catálogo dentro do app.

## PDF e impressão

**Confirmado pelo usuário:** o primeiro MVP deve ter geração real de PDF em formato A4.

**Confirmado pelo usuário:** se cliente ou consultor quiser imprimir, imprimirá a partir do PDF gerado.

**Necessita validação técnica:** biblioteca, estratégia de geração, armazenamento temporário/local, compatibilidade com navegador e fluxo de envio por WhatsApp.

**Fora do MVP sem aprovação adicional:** armazenamento persistente de PDFs/anexos em Cloud Storage.

## Decisões ainda pendentes

- **Necessita validação:** sequência única por ano ou separada por área comercial.
- **Necessita validação:** obrigatoriedade exata final dos campos de orçamento.
- **Necessita validação:** regra de RG, código do cliente, pessoa física e pessoa jurídica.
- **Necessita validação:** limites/percentuais de desconto e momento exato da aprovação gerencial.
- **Necessita validação:** evidência formal de envio, aceite e recusa.
- **Necessita validação:** status oficiais da aprovação gerencial dentro da máquina de estados.
- **Necessita validação:** implementação técnica do PDF A4 e do envio por WhatsApp.
- **Necessita validação:** armazenamento futuro de PDFs/anexos, condicionado a aprovação de Blaze/Storage.
- **Necessita validação:** escopo operacional detalhado de gerências e usuários administradores.