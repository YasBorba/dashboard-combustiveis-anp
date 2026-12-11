#  Preços de Combustíveis no Brasil – 2025

> Em 2025, o etanol só compensou em **4 dos 27 estados**. Dashboard interativo construído a partir de ~786 mil registros de preços da ANP.

**[🔗 Acessar o dashboard interativo](https://datastudio.google.com/reporting/0b7487de-dee9-4419-b299-1b824eaa4fad/page/BnKFG)**

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YasBorba/dashboard-combustiveis-anp/blob/main/03_combustiveis_anp_.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?logo=looker&logoColor=white)

![Dashboard](dashboard_1.png)
![Dashboard](dashboard_2.png)
![Dashboard](dashboard_3.png)

##  Perguntas de negócio

1. Como os preços de gasolina, etanol e diesel variaram em 2025?
2. Quais estados são mais caros e mais baratos?
3. Em quais estados compensou abastecer com etanol (regra dos 70%)?
4. Postos de bandeira branca são mais baratos?

##  Principais descobertas

1. **Alta em fevereiro:** a gasolina subiu de R$ 6,18 para R$ 6,37 (+3,1%). O aumento do ICMS no mesmo mês foi de R$ 0,10 por litro, cerca de metade da alta, o que indica que outros fatores também influenciaram. Depois disso, os preços ficaram estáveis.
2. **O etanol compensou em poucos estados:** na média nacional, o etanol custou 71,4% do preço da gasolina, acima do limite de 70%. Ele só foi vantajoso em MS, MT, SP e PR, estados do Centro-Sul, região produtora de cana-de-açúcar. Em MG e GO ficou praticamente empatado, e no Amapá a relação chegou a ~90%.
3. **A bandeira branca é mais barata:** em todos os combustíveis. Na gasolina comum, a diferença média foi de R$ 0,19 por litro (3,0%), cerca de R$ 9,50 num tanque de 50 litros.

##  Processo

| Etapa | Ferramenta | O que foi feito |
|---|---|---|
| Coleta | Python (Colab) | Download automático dos dados semestrais da ANP |
| Qualidade | pandas | Verificação de vazios, tipos, unidades e valores extremos |
| Limpeza | pandas | Remoção de colunas sem uso, de linhas vazias e do GNV |
| Agregação | pandas | 786 mil registros resumidos em 3.221 linhas (mês × estado × produto × bandeira) |
| Envio | gspread | Exportação direta para o Google Sheets, sem arquivos intermediários |
| Visualização | Looker Studio | Dashboard interativo com filtros por região e estado |

##  Decisões de limpeza

- **813.731** registros originais.
- **9.114 linhas completamente vazias** removidas (linhas em branco no arquivo da ANP).
- **GNV removido** (18.240 registros): é vendido em R$/m³, o que impede a comparação com os outros combustíveis, vendidos por litro.
- Coluna **Valor de Compra** descartada: 100% vazia no período (a série só vai até 2020).
- Colunas de endereço descartadas, por não serem usadas nas análises.
- **Valores extremos mantidos:** os maiores preços de diesel (até R$ 8,39) são de Parintins (AM), cidade abastecida por barco. São preços reais, não erros.

## Metodologia e limitações

- O preço médio é calculado como **soma dos preços ÷ número de coletas**, evitando o erro de tirar a média de médias.
- Os preços vêm de uma pesquisa por amostragem da ANP, não de todos os postos do país.
- As relações apontadas (ex.: ICMS e a alta de fevereiro) são associações, não comprovação de causa.

## 🗂️ Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `03_combustiveis_anp.ipynb` | Coleta, limpeza e agregação dos dados |
| `dashboard_1.png` `dashboard_2.png` `dashboard_3.png` | Print do dashboard |
| `README.md` | Este resumo |

## ▶️ Como executar

Clique em **Abrir no Colab** e use *Ambiente de execução → Executar tudo*. Os dados são baixados automaticamente do site da ANP. A última etapa pede autorização da sua conta Google para criar a planilha no seu Drive.

## 📁 Dados
[Série Histórica de Preços de Combustíveis – ANP](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/serie-historica-de-precos-de-combustiveis)

## 👤 Contato
[LinkedIn](https://www.linkedin.com/in/yasborba/) · [GitHub](https://github.com/YasBorba)
