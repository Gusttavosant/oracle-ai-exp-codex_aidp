# Resultados esperados e regras

[Voltar ao laboratório](README.md)

Estes números são a referência calculada sobre o `clientes.csv` fornecido. Compare-os com as saídas reais dos notebooks e das duas execuções do job. A referência, sozinha, não comprova que sua execução terminou.

## Fonte

100 registros, 11 campos, 95 conteúdos distintos e cinco cópias idênticas excedentes. Os campos, nesta ordem, são:

1. Código
2. Nome do cliente
3. Empresa
4. E-mail
5. Telefone
6. Status
7. Tempo em negociação (dias, fictício)
8. Quantidade de contatos realizados (fictício)
9. Dias desde o último contato (fictício)
10. Valor da proposta (BRL, fictício)
11. Tornou-se ativo em 30 dias (fictício)

Todos entram como texto na bronze. No CSV original, ausências são campos vazios; não há um token explícito de nulo. O hash usa uma serialização estruturada dos 11 campos em ordem fixa para preservar limites entre campos e distinguir vazio de nulo.

## Sete tabelas

| Tabela | Linhas | Conferência adicional |
| --- | ---: | --- |
| `bronze_clientes` | 100 | 95 conteúdos originais distintos |
| `prata_clientes` | 95 | Seis códigos vazios preservados |
| `prata_auditoria_duplicatas` | 5 | Soma de `quantidade_excedente` = 5 |
| `prata_colisoes_codigo` | 6 | Três códigos preenchidos em colisão |
| `ouro_resumo` | 1 | Totais gerais e conversão |
| `ouro_por_status` | 4 | Soma dos registros = 95 |
| `ouro_por_empresa` | 11 | Dez empresas nomeadas e um grupo ausente |

As cinco duplicatas idênticas correspondem aos códigos `003`, `008`, `017`, `028` e `041`: cada grupo tem duas cópias e uma excedente. A comparação usa todos os campos originais, não o código isolado.

Os códigos `018`, `037` e `094` aparecem em dois registros distintos cada. Esses seis registros continuam na prata. Os seis códigos vazios não entram nessa regra. Valores como `16`, `32`, `48`, `64`, `80` e `96` não recebem zeros adicionais.

## Status e conversão

| Status padronizado | Registros |
| --- | ---: |
| Ativo | 38 |
| Inativo | 24 |
| Em negociação | 20 |
| Não informado | 13 |
| Total | 95 |

`Ativo`, `ATIVO` e `ativo` com espaços viram `Ativo`; `Inatvo` vira `Inativo`; `Em negociacao` vira `Em negociação`; vazio e `N/A` viram `Não informado`.

| Desfecho em 30 dias | Registros | Valor lógico |
| --- | ---: | --- |
| Sim | 27 | Verdadeiro |
| Não | 30 | Falso |
| Não se aplica | 38 | Nulo |

**Conversão = 27 ÷ (27 + 30) × 100 = 47,37%.** Uma divisão com denominador zero retorna nulo. “Não se aplica” fica fora apenas desse denominador; os registros permanecem na base e no total de propostas.

## Propostas fictícias

| Indicador | Valor |
| --- | ---: |
| Total das propostas | R$ 3.132.500,00 |
| Maior total por empresa | Sol Nascente |
| Total de Sol Nascente | R$ 362.000,00 |
| Registros de Sol Nascente | 9 |
| Registros sem empresa | 10 |
| Propostas sem empresa | R$ 283.500,00 |

Os cálculos usam tipo decimal. Os valores não representam receita realizada, preços reais ou resultados comerciais de clientes Oracle.

## Qualidade e auditoria

O notebook prata mantém os 11 originais e acrescenta campos tratados e indicadores. Formato de e-mail e telefone é uma verificação sintática explicada no notebook; não comprova existência do endereço ou titularidade do número. Ausência e formato inválido têm estados separados. O mesmo vale para os campos numéricos.

Nesta fonte, após remover somente cópias idênticas, há nove e-mails vazios e oito telefones vazios. Os quatro indicadores numéricos da fonte estão preenchidos e são válidos segundo as regras do exercício.

## Segunda execução

As sete contagens, status, códigos em colisão, conversão e valores de propostas devem permanecer iguais. Os notebooks escrevem em modo de substituição nas tabelas do exercício. A URI de origem permanece a mesma; timestamps de carga e durações podem mudar.

O verificador [scripts/verificar-dados.py](scripts/verificar-dados.py) permite ao facilitador conferir a referência local com Python, opcionalmente. Ele não é necessário para o participante e não acessa a OCI.
