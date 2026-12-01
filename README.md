# Custos da construção civil em São Paulo (2020 a 2026)

Análise de como subiram os custos de construção em São Paulo desde 2020, com dados públicos do SINAPI (Caixa) e dos índices INCC e IPCA (Banco Central).

![Dashboard](dashboard/dashboard.png)

## Por que este projeto

Trabalhei montando e automatizando planilhas de orçamento de esquadrias de alumínio. Este projeto responde perguntas que eu via no dia a dia: quanto o custo de obra subiu de verdade, e o que puxou essa alta.

## Perguntas respondidas

1. **O custo da construção subiu mais que a inflação?** Sim. O INCC subiu 68% desde jan/2020, contra 45% do IPCA.
2. **Quais insumos subiram mais?** Na pandemia (2020 a 2022), o aço subiu 84% e o alumínio 41%. O aço parou de subir depois de 2022, e o alumínio voltou a subir 27% entre 2024 e 2026.
3. **O que pesa mais no custo de um serviço?** Numa janela de alumínio, o próprio produto é 91% do custo. Numa parede de bloco cerâmico, a mão de obra é 62%.
4. **Materiais ou mão de obra puxaram a alta?** Os materiais dispararam na pandemia enquanto os salários quase não subiram (+4,8%). Depois a mão de obra liderou: +24,6% entre 2022 e 2024.
5. **Quanto custaria hoje uma janela orçada em 2020?** Uma janela de correr de 2 folhas (1,2 m²) foi de R$ 272 para R$ 444, alta de 63%.

## Ferramentas

- **Python (pandas):** coleta e limpeza das planilhas do SINAPI e dos CSVs do Banco Central
- **PostgreSQL:** banco de dados e consultas SQL
- **Power BI:** modelagem (tabela calendário, esquema estrela), medidas DAX e dashboard

## Estrutura do repositório

| Pasta | Conteúdo |
|---|---|
| `notebooks/` | Scripts Python 01 a 07: leitura, limpeza, junção e carga no PostgreSQL |
| `sql/` | Consultas 01 a 07 usadas nas análises |
| `data/processed/` | CSVs limpos (os arquivos brutos não vão para o GitHub) |
| `dashboard/` | Arquivo do Power BI e print do dashboard |

## Fontes dos dados

- **SINAPI (Caixa):** preços de insumos e composições de São Paulo, sem desoneração. Meses usados: jan/2020, jan/2022, dez/2024 e out/2026.
- **INCC (série 192) e IPCA (série 433):** Sistema Gerenciador de Séries Temporais do Banco Central.

## Como reproduzir

1. Instale as bibliotecas: `pip install -r requirements.txt`
2. Baixe os arquivos do SINAPI no site da Caixa e coloque em `data/raw/sinapi/AAAA-MM/`
3. Rode os scripts de `notebooks/` em ordem, de dentro dessa pasta. Os scripts 05 e 06 pedem a senha do PostgreSQL.
4. Rode as consultas de `sql/` no PostgreSQL e abra o `.pbix` no Power BI.

## Limitações

- A variação dos insumos usa a **mediana sem peso**: cada item conta igual. Já o INCC é ponderado, por isso os números não batem exatamente.
- **INCC e IPCA são índices nacionais**, não só de São Paulo. Os preços do SINAPI são de SP.
- Na consulta 07, a mão de obra da janela foi calculada **sem encargos sociais**. A diferença para o valor oficial da Caixa é de cerca de 1%.
- O gráfico de grupos usa os números das consultas SQL por período. Calcular a mediana por grupo direto no Power BI distorcia o resultado, porque a mistura de itens muda de um mês para outro.
- As tabelas de composição e da janela no Power BI foram digitadas a partir das planilhas da Caixa.
- Só 4 meses foram analisados. Um próximo passo seria incluir todos os meses e automatizar a coleta.
