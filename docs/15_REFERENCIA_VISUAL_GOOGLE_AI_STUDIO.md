# Referência Visual e Funcional - Google AI Studio

## Objetivo do documento

Registrar as evidências dos nove prints do protótipo antigo para orientar decisões futuras do Hub Renovel V2.

- **Referência visual do app antigo:** os prints documentam interface e fluxo, não código ou arquitetura.
- **Fluxo previsto:** somente ideias compatíveis com as specs aprovadas podem orientar o design futuro.
- **Necessita validação:** nenhum campo, componente ou comportamento se torna regra definitiva por aparecer nos prints.
- **Fora do escopo da fase inicial:** copiar código, importar o projeto Google AI Studio, recriar telas, instalar dependências ou configurar Firebase.

## Material analisado

| Print | Conteúdo | Classificação |
| --- | --- | --- |
| 1 | estrutura global e Dados do Cliente | Referência visual do app antigo |
| 2 | configuração do veículo | Referência visual do app antigo |
| 3 | itens de série e opcionais | Referência visual do app antigo |
| 4 | observações e início do resumo | Referência visual do app antigo |
| 5 | resumo do veículo | Referência visual do app antigo |
| 6 | condições comerciais | Referência visual do app antigo |
| 7 | financiamento e observações extras | Referência visual do app antigo |
| 8 | início da revisão/prévia | Referência visual do app antigo |
| 9 | fim da prévia e ações finais | Referência visual do app antigo |

- **Melhoria recomendada:** usar somente dados fictícios identificados em protótipos e testes; não reproduzir os dados pessoais visíveis nos prints.

## Estrutura compartilhada

### Menu lateral

- **Referência visual do app antigo:** barra escura, marca, item ativo amarelo, identificação do usuário e saída.
- **Referência visual do app antigo:** Dashboard, Novo Orçamento, Orçamentos, Processos de Venda, Documentos, Tutoriais, Arquivos Úteis, Usuários, Catálogo e Administração.
- **Fluxo previsto:** navegação modular com contexto atual destacado.
- **Melhoria recomendada:** mostrar apenas módulos autorizados e permitir recolhimento em telas menores.
- **Necessita validação:** ordem, nomes, ícones, agrupamentos e visibilidade por perfil.

### Busca superior

- **Referência visual do app antigo:** busca por cliente, orçamento ou número, notificações e botão Novo Orçamento.
- **Fluxo previsto:** busca pode acelerar a localização de cliente e orçamento existente.
- **Melhoria recomendada:** agrupar resultados por tipo, indicar escopo e aplicar permissões/LGPD.
- **Necessita validação:** formatos pesquisáveis, busca parcial e notificações.

### Indicador de etapas

- **Referência visual do app antigo:** Dados do Cliente, Veículo, Pagamento e Revisão e Prévia, com estados atual e concluído.
- **Fluxo previsto:** preservar as quatro macroetapas da spec.
- **Melhoria recomendada:** não depender apenas de cor; mostrar erros, bloqueios e proteção contra perda de dados.
- **Necessita validação:** navegação direta, salvamento automático e critérios de conclusão.

### Aparência e rodapé

- **Referência visual do app antigo:** cartões brancos, fundo cinza-claro, ação primária amarela e ações secundárias azuis.
- **Referência visual do app antigo:** rodapé com suporte e indicador de conexão Firestore.
- **Melhoria recomendada:** redesenhar identidade, contraste, responsividade e acessibilidade.
- **Necessita validação:** necessidade do indicador; conexão não comprova autorização ou segurança.

## Fluxo visual do orçamento

### 1. Dados do Cliente

**Campos visíveis**

- **Referência visual do app antigo:** nome completo, CPF/CNPJ, e-mail, telefone/WhatsApp e código do cliente opcional.
- **Referência visual do app antigo:** CEP, rua/logradouro, número, complemento, bairro, cidade e UF em bloco recolhível.
- **Referência visual do app antigo:** nome, CPF/CNPJ e telefone aparecem obrigatórios; endereço aparece como não obrigatório.
- **Necessita validação:** obrigatoriedade, pessoa física/jurídica, RG, endereço e código, conforme `docs/12_CADASTRO_CLIENTE_SPEC.md`.

**Botões e ações**

- **Referência visual do app antigo:** Preencher exemplo, Recolher dados e Próxima etapa.
- **Fluxo previsto:** buscar cadastro existente antes de criar cliente.
- **Melhoria recomendada:** limitar Preencher exemplo a demonstrações fictícias e tornar a deduplicação visível.
- **Fora do escopo da fase inicial:** integração real de CEP ou sistema externo.

### 2. Montagem do Veículo

**Campos visíveis**

- **Referência visual do app antigo:** modelo Renault, versão, motorização, câmbio, ano/modelo, cor e chassi opcional.
- **Referência visual do app antigo:** modelo e versão são selecionados; dados técnicos aparecem preenchidos.
- **Referência visual do app antigo:** ausência de cor gera alerta e entrada manual.
- **Fluxo previsto:** carregar dados técnicos de base validada por modelo, versão e ano/modelo.
- **Melhoria recomendada:** distinguir dado de catálogo, valor editável e exceção manual.
- **Necessita validação:** compatibilidade, campos editáveis, chassi e cor manual.

### 3. Itens de série

- **Referência visual do app antigo:** cartões com seleção/remoção, Restaurar padrão e Adicionar item.
- **Referência visual do app antigo:** exemplos incluem airbags, estabilidade, ar-condicionado, direção elétrica e rádio; não formam catálogo oficial.
- **Referência visual do app antigo:** texto indica carregamento conforme modelo e versão.
- **Fluxo previsto:** carregar itens da base técnica revisada e permitir ajustes conforme permissão.
- **Melhoria recomendada:** mostrar origem/versão e distinguir alteração local da base padrão.
- **Necessita validação:** quem altera itens, justificativa e efeito de Restaurar padrão.
- **Fora do escopo da fase inicial:** extração automática de catálogo.

### 4. Opcionais e acessórios

- **Referência visual do app antigo:** descrição comercial, observação, preço adicional, Adicionar, selecionar e excluir.
- **Fluxo previsto:** combinar itens reutilizáveis e manuais vinculados ao orçamento, conforme permissão.
- **Melhoria recomendada:** substituir estados ambíguos por incluso, sob consulta ou valor informado.
- **Necessita validação:** preço obrigatório, aprovação e permissão para item rápido.

### 5. Observações comerciais e internas

- **Referência visual do app antigo:** observações comerciais são públicas e aparecem no orçamento.
- **Referência visual do app antigo:** observações internas são restritas e não aparecem no orçamento.
- **Fluxo previsto:** manter separação inequívoca entre conteúdo público e interno.
- **Melhoria recomendada:** aplicar aviso, autorização e testes contra vazamento na prévia, impressão e envio.
- **Necessita validação:** perfis, retenção, auditoria e limites do conteúdo interno.

### 6. Resumo automático do veículo

- **Referência visual do app antigo:** modelo, versão, ano/modelo, cor, motorização, transmissão e contagens de itens/opcionais.
- **Referência visual do app antigo:** consolida escolhas anteriores; não evidencia extração por IA.
- **Fluxo previsto:** oferecer conferência antes de avançar.
- **Melhoria recomendada:** chamar de Resumo do Veículo ou Resumo Gerado pelo Sistema.
- **Necessita validação:** edição, bloqueios e detalhamento.
- **Fora do escopo da fase inicial:** inferência ou extração automática instável.

### 7. Condições comerciais e pagamento

**Campos visíveis**

- **Referência visual do app antigo:** valor de tabela, desconto, entrada, valor final, emissão e validade.
- **Referência visual do app antigo:** opção de financiamento/parcelamento e observações adicionais.
- **Referência visual do app antigo:** condições financeiras ficam ocultas quando não selecionadas.
- **Referência visual do app antigo:** aviso exige valores manuais e limita catálogo a dados técnicos.
- **Referência visual do app antigo:** valor final aparece calculado, mas editável.

**Botões e ações**

- **Referência visual do app antigo:** Voltar e Próxima etapa.
- **Fluxo previsto:** consultor informa valores manualmente conforme negociação e aprovação aplicável.
- **Melhoria recomendada:** explicitar cálculo e rastrear qualquer ajuste autorizado.
- **Necessita validação:** fórmula, aprovação, financiamento, datas e validade.
- **Fora do escopo da fase inicial:** simulação ou integração financeira real.

### 8. Revisão e prévia

**Conteúdo visível**

- **Referência visual do app antigo:** página A4 com marca, número, cliente, consultor, vencimento, veículo, itens, pagamento, emissão e assinatura/identificação.
- **Referência visual do app antigo:** composição de preço com valor, desconto, valor final e entrada/parcelamento.
- **Fluxo previsto:** revisar somente conteúdo do cliente, sem observações internas.
- **Melhoria recomendada:** usar dados fictícios em demonstração, indicar campos ausentes e versão.
- **Necessita validação:** layout, assinatura, dados do consultor, número, impressão e conteúdo obrigatório.
- **Fora do escopo da fase inicial:** PDF definitivo e envio real.

**Botões e ações**

- **Referência visual do app antigo:** Salvar rascunho, Imprimir A4, Enviar p/ cliente, Gerar Venda, Voltar e Concluir fluxo.
- **Fluxo previsto:** substituir **Gerar Venda** por **Converter em Processo de Venda**.
- **Melhoria recomendada:** eliminar ambiguidade entre converter e concluir.
- **Necessita validação:** envio, conversão, conclusão, estados e permissões.

### 9. Gestão de orçamentos

- **Referência visual do app antigo:** a tela de Gestão de Orçamentos foi identificada parcialmente nos prints.
- **Referência visual do app antigo:** elementos visíveis: título **Gestão de Orçamentos**, busca por número VN, cliente, CPF/CNPJ ou veículo, botão **Novo Orçamento**, botão/filtro **Filtros**, card/lista de orçamento, número do orçamento, status **Enviado ao cliente**, nome do cliente, consultor responsável, veículo, preço final, validade, botão **Converter** e menu de ações.
- **Necessita validação:** detalhes dos filtros, ações do menu de três pontos, regras para editar orçamento, regras para excluir/cancelar orçamento, regras para converter orçamento e visualização detalhada do orçamento salvo.
- **Fluxo previsto:** usar `docs/05_FLUXOS_PREVISTOS.md` e `docs/10_MODULO_ORCAMENTO_SPEC.md` na validação futura.
- **Melhoria recomendada:** obter referência completa antes de decidir layout final, permissões ou ações em massa.

## Referências aproveitáveis

- **Fluxo previsto:** wizard de quatro etapas com progresso e retorno.
- **Fluxo previsto:** navegação modular e chamada clara para novo orçamento.
- **Fluxo previsto:** agrupamento entre configuração, itens, opcionais, observações e resumo.
- **Fluxo previsto:** separação explícita entre informação pública e interna.
- **Fluxo previsto:** alerta de preenchimento manual de valores.
- **Fluxo previsto:** prévia A4 antes de salvar, imprimir, enviar ou converter.
- **Melhoria recomendada:** preservar a hierarquia, redesenhando acessibilidade, permissões e erros.

## Pontos que devem ser melhorados

- **Melhoria recomendada:** integrar busca/cadastro central de cliente.
- **Melhoria recomendada:** reduzir rolagem da etapa Veículo com agrupamentos testados.
- **Melhoria recomendada:** comunicar obrigatoriedade, origem e erros sem depender de cor.
- **Melhoria recomendada:** separar cálculo comercial de ajuste autorizado.
- **Melhoria recomendada:** proteger dados pessoais em busca, prévia, logs e demonstrações.
- **Melhoria recomendada:** alinhar ações finais à máquina de estados.

## Pontos que devem ser evitados

- **Fora do escopo da fase inicial:** copiar código, componentes, arquitetura ou configuração do Google AI Studio.
- **Fora do escopo da fase inicial:** extração automática de catálogo do protótipo.
- **Fora do escopo da fase inicial:** upload, Storage, PDF definitivo, envio real e integração financeira.
- **Melhoria recomendada:** evitar dados reais ou exemplos que pareçam reais.
- **Melhoria recomendada:** evitar Gerar Venda e conversão sem completude, validade e permissão.
- **Melhoria recomendada:** evitar tratar conexão como prova de segurança.

## Catálogo na nova versão

- **Fluxo previsto:** catálogo será base técnica validada, não fonte automática do preço final.
- **Fluxo previsto:** extração manual ou assistida exige revisão humana antes da publicação.
- **Fluxo previsto:** usuários autorizados poderão editar o orçamento; base padrão exige permissão administrativa.
- **Melhoria recomendada:** registrar origem, versão, revisor, histórico e restauração.
- **Necessita validação:** responsáveis, aprovação, permissões e efeito em orçamentos existentes.

## Dúvidas de validação

1. **Necessita validação:** a busca será global ou limitada por módulo/perfil?
2. **Necessita validação:** endereço continuará opcional no orçamento?
3. **Necessita validação:** quais dados do veículo são bloqueados ou editáveis?
4. **Necessita validação:** consultor pode remover item de série?
5. **Necessita validação:** como representar opcional incluso, sob consulta ou precificado?
6. **Necessita validação:** qual fórmula comercial e quando permitir ajuste?
7. **Necessita validação:** quais campos aparecem com financiamento?
8. **Necessita validação:** qual diferença entre salvar, concluir e converter?
9. **Necessita validação:** qual canal de envio e evidência de aceite?
10. **Necessita validação:** quais detalhes complementares orientarão Gestão de Orçamentos além da referência parcial identificada?

## Próximos passos

- **Fluxo previsto:** revisar o inventário com consultores, gestão e responsáveis pelo catálogo.
- **Necessita validação:** decidir quais referências entram no design e quais serão descartadas.
- **Fora do escopo da fase inicial:** transformar este documento em telas ou código antes das aprovações.
