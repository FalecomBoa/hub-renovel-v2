# SPEC Master - Hub Renovel V2

## Objetivo do documento

Consolidar a visão do produto, seus atores, capacidades, limites e critérios gerais de evolução.

## Informações confirmadas

- **Confirmado pelo usuário:** o Hub centralizará clientes, orçamentos e futuros processos/documentos.
- **Confirmado pelo usuário:** o fluxo inicial é autenticar, autorizar, localizar ou criar cliente, montar orçamento, revisar, salvar/enviar/imprimir e eventualmente converter.
- **Confirmado pelo usuário:** a ação final será chamada **Converter em Processo de Venda**.
- **Confirmado pelo usuário:** a nomenclatura **Gerar Venda** não deve ser usada na nova versão.
- **Confirmado pelo usuário:** catálogo é base técnica/descritiva, não fonte automática do preço final.
- **Confirmado pelo usuário:** documentos e fluxos financeiros são evoluções futuras.

## Hipóteses técnicas

- **Hipótese técnica:** domínios iniciais: Identidade e Acesso, Clientes, Orçamentos, Catálogo e Auditoria.
- **Hipótese técnica:** versões imutáveis ou snapshots preservarão o conteúdo enviado ao cliente.
- **Hipótese técnica:** comandos sensíveis serão autorizados no backend/regras, não apenas ocultados na interface.

## Regras previstas

- **Regra prevista:** login Google exige validação adicional de usuário autorizado, perfil e permissões.
- **Regra prevista:** CPF/CNPJ normalizado ajuda a impedir duplicidade de clientes.
- **Regra prevista:** orçamento incompleto ou vencido não pode ser convertido.
- **Regra prevista:** mudanças de status registram ator, data e ação.
- **Regra prevista:** observações internas nunca aparecem em material do cliente.
- **Fora do escopo da fase 1:** Storage, anexos, PDF definitivo, envio real e aceite formal online.

## Pontos pendentes

- **Necessita validação:** campos obrigatórios e transições oficiais de status.
- **Necessita validação:** formato de número do orçamento e escopo da sequência.
- **Necessita validação:** canal de envio, aceite e aprovação de desconto.
- **Pendente de aprovação:** billing e armazenamento de documentos.

## Perguntas de validação

1. Qual é o menor fluxo completo que caracteriza o piloto bem-sucedido?
2. Um orçamento enviado pode ser editado ou deve gerar obrigatoriamente uma nova versão?
3. Quais condições comerciais exigem aprovação gerencial?
4. Quem pode converter o orçamento em processo de venda?

## Próximos passos

1. Aprovar limites do módulo 1 e critérios de aceite.
2. Fechar matriz de permissões e máquina de estados.
3. Transformar as specs aprovadas em plano técnico testável.
