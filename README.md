# Luz Para Todos: Universal Access to Electricity in Brazil

By [Peter Gonçalves Morris](https://github.com/morrisgpeter) and [Rubens José Teixeira Machado Neto](https://github.com/RubensMachado-Dev).

**The North and Northeast accounted for 2.58 million of the 3.55 million household connections recorded in the analysis (72.7%).**

![Five bars show household connections by region: Northeast 1,732,943; North 848,785; Southeast 510,023; Centre-West 242,894; South 215,991.](households-by-region.png)

*Source: June 2021 Ministry of Mines and Energy data extract, aggregated in the project notebook.*

## What we investigated

Brazil’s 2000 census found that more than 11 million people lived without electricity. The Luz Para Todos programme was launched to expand access, particularly in rural areas. We examined where the programme connected households, how its results compared with its initial targets, and how funding was distributed.

## How we analysed the data

We cleaned and aggregated Ministry of Mines and Energy records on connections and funding, and used the 2000 and 2010 demographic censuses for context. The analysis uses Python, pandas, GeoPandas, Matplotlib and Seaborn.

- [View the analysis notebook](Codigo_Luz_para_Todos_Peter_e_Rubens.ipynb)
- [Ministry of Mines and Energy data archive](https://www.gov.br/mme/pt-br/acesso-a-informacao/dados-abertos/arquivos-dados-abertos/pda-2021)

The notebook uses Google Colab and still points to the original Google Drive input paths. Those paths need to be updated before it can be run with a different copy of the data.

## Additional figures from the original study

- [Household connections by year](https://user-images.githubusercontent.com/69020265/161005663-6fcf7a2f-5df2-479d-99e8-a3ed2e53275d.png)
- [Household connections by state](https://user-images.githubusercontent.com/69020265/161005804-6a41515e-d883-47de-ac86-1a5875a3eb25.png)
