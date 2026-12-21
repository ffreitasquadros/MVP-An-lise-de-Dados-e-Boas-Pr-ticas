# MVP: Análise sobre consumo interno, produtores e exportações do café (1990–2018)

## Informações acadêmicas
- **Fernanda de Freitas Quadros**
- **Instituição:** PUC-Rio
- **Disciplina:** Análise de Dados e Boas Práticas
- **Data:** 20/12/2026

Este repositório contém o MVP da disciplina **Análise de Dados e Boas Práticas**, com uma análise exploratória da produção, do consumo interno e da exportação de café nos 55 países produtores da International Coffee Organization (ICO).

📓 **[Acesse o notebook](<Análise_sobre_consumo_interno,_produtores_e_exportações,_do_café_durante_o_período_de_1990_a_2018.ipynb>)**

## Objetivo do projeto

Descrever a evolução da produção, do consumo interno e da exportação de café entre 1990 e 2018, avaliando se a produção e a exportação se concentraram em poucos países e como o crescimento do consumo interno afetou a exportação do Brasil.

## Perguntas de pesquisa

- **H1:** Como a produção, o consumo interno e as exportações de café evoluíram entre 1990 e 2018? A lista dos maiores produtores, consumidores e exportadores mudou?
- **H2:** A produção e a exportação de café estão cada vez mais concentradas em poucos países?
- **H3:** No Brasil, o consumo interno cresceu no mesmo ritmo que a produção? Esse crescimento afetou a quantidade de café disponível para exportação?

## Metodologia

- Verificação da qualidade dos dados: tipos, ausências, duplicidades, inconsistências e valores extremos.
- Reorganização das 3 tabelas para o formato longo e junção em uma base única (país × ano).
- Tratamento dos valores inválidos da exportação do Brasil em 2014, 2015 e 2019.
- Alinhamento entre ano-safra (produção e consumo) e ano civil (exportação).
- Comparação entre o início e o fim do período com médias de 3 anos (1990–1992 e 2016–2018).
- Visualizações para cada pergunta e interpretação dos resultados.

## Principais resultados

Comparação entre as médias de 1990–1992 e 2016–2018:

| Indicador | Variação |
|---|---|
| Produção dos 55 países | +70,1% |
| Consumo interno dos 55 países | +144,3% |
| Exportação dos 55 países | +56,4% |

| Indicador | 1990–92 | 2016–18 | Variação |
|---|---|---|---|
| Participação do Brasil e do Vietnã na produção | 32,2% | 53,4% | +21,2 p.p. |
| Participação do Brasil e do Vietnã na exportação | 26,0% | 50,9% | +24,9 p.p. |
| Brasil: consumo interno / produção | 28,7% | 37,5% | +8,8 p.p. |
| Brasil: exportação / produção | 63,8% | 57,7% | −6,1 p.p. |

*p.p. = pontos percentuais (diferença entre duas porcentagens).*

O consumo interno foi a medida que mais cresceu em termos percentuais, enquanto a produção e a exportação ficaram mais concentradas no Brasil e no Vietnã. No Brasil, o consumo interno cresceu mais rápido que a produção. Com isso, a exportação passou a representar uma parte menor do café produzido no país, embora o volume exportado tenha aumentado.

A análise é descritiva: identifica padrões e relações entre as variáveis, mas não estabelece causalidade.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Estrutura do repositório

- `Análise_sobre_consumo_interno,_produtores_e_exportações,_do_café_durante_o_período_de_1990_a_2018.ipynb`: notebook com a análise completa.
- `Coffee_production.csv`: produção de café por país.
- `Coffee_domestic_consumption.csv`: consumo interno de café por país.
- `Coffee_export.csv`: exportação de café por país.
- `README.md`: descrição do projeto.

##  Observação sobre o notebook

Este MVP também foi desenvolvido como um exercício de aprendizado, por se tratar do meu primeiro projeto de análise de dados dessa natureza. Por esse motivo, o notebook apresenta comentários detalhados no código e explicações ao longo das etapas, elaborados principalmente para registrar o processo, organizar o raciocínio e facilitar minha própria compreensão de cada procedimento realizado. Durante o desenvolvimento, alguns trechos foram reescritos e revisados diversas vezes, o que pode resultar em certa repetição de informações. Optei por manter esse nível de detalhamento por considerar importante documentar cada etapa para meu próprio acompanhamento, tornando o processo de análise mais transparente e facilitando sua retomada e compreensão.

## Como executar

O notebook pode ser acessado de duas formas:

1. **Pelo GitHub (recomendado):** o notebook foi publicado neste repositório pela opção do próprio Colab **"Arquivo → Salvar uma cópia no GitHub"**, com a opção **"Incluir um link para o Colab"** marcada. Ao abrir o notebook no GitHub, basta clicar no botão **"Open in Colab"**, no topo do arquivo. Por esse caminho, o notebook abre e todas as células podem ser executadas de uma vez (**Ambiente de execução → Executar tudo**).

2. **Pelo link direto do Google Colab:** por essa opção, executar todas as células de uma vez pode apresentar erro, como comentado no encontro do dia 16/11/2026 e relatado por alguns alunos no Discord. Nesse caso, basta executar as células uma a uma, na ordem em que aparecem (**Shift + Enter**), e o problema não ocorre.
   https://colab.research.google.com/drive/1z5p4xyWFOwaOAdLGU1U88REh4AQ2iFY4?usp=sharing

Nas duas formas, os dados são lidos diretamente deste repositório pelos links *raw* do GitHub, sem necessidade de download.

## Referências

- INTERNATIONAL COFFEE ORGANIZATION (ICO). Historical data on the global coffee trade — 1990 onwards. Disponível em: https://www.ico.org/new_historical.asp.
- MICHALS22. Coffee dataset. Kaggle. Disponível em: https://www.kaggle.com/datasets/michals22/coffee-dataset.
- PANDAS DEVELOPMENT TEAM. pandas documentation (funções melt e merge). Disponível em: https://pandas.pydata.org/docs/.
- PANDAS DEVELOPMENT TEAM. Cookbook. In: pandas documentation (versão 3.1.2). - Disponível em: https://pandas.pydata.org/pandas-docs/stable/user_guide/cookbook.html#cookbook.
- MATPLOTLIB DEVELOPMENT TEAM. Matplotlib documentation. Disponível em: https://matplotlib.org/stable/.

                                                                                                                                Licença: CC0 1.0 – Domínio Público
