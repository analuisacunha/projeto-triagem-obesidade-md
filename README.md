# Triagem Automática de Beneficiários - Classificação de Níveis de Obesidade

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen)

Modelo de classificação que lê o questionário de saúde de um beneficiário de plano de saúde, prevê a sua faixa de peso e o encaminha automaticamente para o programa de prevenção adequado.

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Objetivo](#objetivo)
- [Fontes de dados](#fontes-de-dados)
- [Pipeline](#pipeline)
- [Principais insights](#principais-insights)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Tecnologias](#tecnologias)
- [Contexto acadêmico](#contexto-acadêmico)
- [Licença](#licença)

## Sobre o projeto

Projeto final da disciplina de Mineração de Dados e Inteligência de Negócio. O cenário é uma operadora de plano de saúde que aplica um questionário na adesão (peso, altura, alimentação, atividade física e rotina), mas analisa as respostas à mão, então quem mais precisa de acompanhamento não é encaminhado a tempo.

Foram comparados três modelos de classificação (KNN, Árvore de Decisão e Random Forest). Também foram testados agrupamentos não supervisionados (K-Means, clusterização hierárquica e DBSCAN), para ver se os perfis surgiam sem usar o rótulo. O Random Forest, o mais preciso, classifica cada pessoa em 7 faixas de peso, e cada faixa leva a um de 4 programas. O resultado foi apresentado em um dashboard de KPIs no Looker Studio e em uma apresentação executiva para público não técnico.

| Faixa prevista | Programa |
| --- | --- |
| Baixo peso | Recuperação nutricional |
| Peso normal | Manutenção |
| Sobrepeso I e II | Prevenção |
| Obesidade I, II e III | Acompanhamento clínico |

## Objetivo

- Classificar automaticamente cada beneficiário em uma das 7 faixas de peso a partir do questionário.
- Encaminhar cada pessoa ao programa certo, sem que ninguém com obesidade fique fora do acompanhamento clínico.
- Identificar quais informações do questionário mais pesam na decisão do modelo.
- Comunicar os resultados a gestores não técnicos, com KPIs e recomendações de negócio.

## Fontes de dados

| Fonte | Descrição |
| --- | --- |
| [Estimation of Obesity Levels Based On Eating Habits and Physical Condition (UCI)](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+phys) | 2.111 pessoas do México, do Peru e da Colômbia, com 16 informações de saúde e rotina e o nível de obesidade de cada uma. Licença CC BY 4.0. |

## Pipeline

```
obesitydataset.csv
       ↓
  EDA (IMC calculado à parte, fora das features)
       ↓
  Mapeamento de variáveis binárias e ordinais
       ↓
  Divisão treino/teste (70/30, estratificada)
       ↓
  StandardScaler e one-hot ajustados só no treino
       ↓
  KNN  ·  Árvore de Decisão  ·  Random Forest
  (em paralelo, sem o alvo: K-Means  ·  Hierárquico  ·  DBSCAN)
       ↓
  Avaliação no teste (acurácia, matriz de confusão, F1, OOB)
       ↓
  KPIs de negócio → dashboard (Looker Studio) e apresentação
```

**Decisões técnicas relevantes:**

- **Sem data leakage:** a divisão treino/teste vem antes da padronização, do one-hot e do PCA, que aprendem só com os dados de treino.
- **Profundidade da árvore por validação cruzada:** o `max_depth` foi escolhido com validação cruzada de 5 folds no treino, e o teste ficou reservado para a medida final.
- **Mapeamento fixo antes do split:** as variáveis binárias e ordinais usam um dicionário fixo, que não aprende nada dos dados, então não causam vazamento.
- **Random Forest com 200 árvores:** o OOB score serviu como segunda verificação, independente da divisão treino/teste.
- **Matriz por programa:** no dashboard, a matriz de confusão 7×7 foi agrupada em 4×4 (um por programa), porque é a decisão que importa para o negócio.

## Principais insights

- **O Random Forest foi o melhor modelo:** 94,8% de acerto na faixa exata no teste e 94,1% de OOB, contra 94,2% da Árvore de Decisão e 83,9% do KNN.
- **99,3% das pessoas com obesidade** foram encaminhadas ao acompanhamento clínico (290 de 292). As 2 que escaparam foram para a Prevenção, então não ficaram sem atendimento.
- **95,6% dos beneficiários** foram encaminhados ao programa certo (606 de 634 no teste).
- **Os erros acontecem só entre faixas vizinhas:** ninguém com peso normal foi parar no acompanhamento clínico.
- **Peso e altura decidem a faixa**, como no IMC: juntos somam cerca de 46% da importância. Os hábitos pesam pouco cada um, mas diferenciam as pessoas e indicam por onde começar cada programa.
- **Quase todas as pessoas com obesidade têm histórico familiar de sobrepeso**, contra cerca de metade nas faixas de baixo peso e peso normal.
- **Os agrupamentos não reproduziram as faixas de peso:** com K=4, o K-Means teve silhueta de 0,19 e ARI de 0,12 em relação ao rótulo real. Os grupos se sobrepõem bastante, por isso o modelo supervisionado foi o escolhido para a triagem.
- **O PCA não trouxe ganho:** foram necessários 16 componentes para reter 95% da variância, porque as variáveis são pouco correlacionadas entre si.
- **Limitação:** cerca de 77% da base foi gerada sinteticamente (SMOTE), e peso e altura são autodeclarados. Antes de uso real, o modelo precisaria ser validado com dados da própria operadora.

## Estrutura do repositório

```
projeto-triagem-obesidade-md/
├── dados/
│   ├── obesitydataset.csv        # base original da UCI
│   └── dashboard/                # CSVs que alimentam o Looker Studio
├── dashboard/
│   └── dashboard_triagem.pdf     # painel de KPIs exportado do Looker Studio
├── apresentacao/
│   └── apresentacao_triagem.pdf  # apresentação executiva (12 slides)
├── analise_obesidade.ipynb       # notebook com EDA, modelos, agrupamentos e avaliação
├── requirements.txt              # dependências do notebook
├── .gitignore
├── LICENSE
└── README.md
```

## Como executar

Requer Python 3 e Jupyter Notebook (ou Google Colab).

```bash
git clone https://github.com/Ana-3105-Pessoal/projeto-triagem-obesidade-md.git
cd projeto-triagem-obesidade-md
pip install -r requirements.txt
jupyter notebook analise_obesidade.ipynb
```

> No Google Colab, envie o arquivo `dados/obesitydataset.csv` para a sessão e ajuste o caminho na célula de leitura dos dados.

## Tecnologias

- Python
- Pandas e NumPy
- Scikit-learn
- Matplotlib e Seaborn
- Jupyter Notebook / Google Colab
- Looker Studio
- Canva

## Contexto acadêmico

**Mineração de Dados e Inteligência de Negócio** - 4º Semestre
Centro Universitário SENAC (UNISENAC) - 2026

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

O conjunto de dados é da UCI Machine Learning Repository, sob licença CC BY 4.0: Mendoza Palechor, F.; De la Hoz Manotas, A. (2019). *Estimation of Obesity Levels Based On Eating Habits and Physical Condition*. DOI: [10.24432/C5H31Z](https://doi.org/10.24432/C5H31Z).
