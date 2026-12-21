# \# DataPilot – Dashboard Inteligente de Vendas

# 

# O DataPilot é um painel interativo de vendas desenvolvido em Python. O projeto realiza a preparação e análise de dados, calcula indicadores de desempenho e permite consultar informações em português por meio de um assistente de IA integrado ao OpenRouter.

# 

# As métricas são calculadas pelo próprio Python, enquanto a IA interpreta os resultados e responde às perguntas do usuário.

# 

# \## Funcionalidades

# 

# \- Inspeção, limpeza e preparação dos dados de vendas com pandas.

# \- Cálculo de indicadores de desempenho:

# &#x20; - Receita total.

# &#x20; - Pedidos concluídos.

# &#x20; - Total de pedidos.

# &#x20; - Unidades vendidas.

# &#x20; - Clientes únicos.

# &#x20; - Ticket médio.

# &#x20; - Taxa de cancelamento.

# &#x20; - Receita mensal.

# \- Dashboard interativo desenvolvido com Streamlit.

# \- Gráfico de evolução mensal da receita utilizando Plotly Express.

# \- Assistente de IA que responde perguntas sobre os dados em português.

# \- Tool Calling: o modelo escolhe as ferramentas disponíveis conforme a pergunta, e o Python executa os cálculos.

# 

# \## Tecnologias utilizadas

# 

# \- \*\*Python:\*\* linguagem principal do projeto.

# \- \*\*Pandas:\*\* tratamento e análise dos dados.

# \- \*\*Streamlit:\*\* desenvolvimento da interface interativa.

# \- \*\*Plotly Express:\*\* criação de gráficos.

# \- \*\*OpenRouter:\*\* integração com modelos de linguagem.

# \- \*\*Jupyter Notebook:\*\* análise exploratória e documentação do processo de ETL.

# 

# \## Estrutura do projeto

# 

# ```text

# data-pilot-main/

# │

# ├── data/

# │   └── sales.csv

# │

# ├── data\_processed/

# │   └── sales\_clean.csv

# │

# ├── src/

# │   ├── app.py

# │   ├── llm.py

# │   ├── metrics.py

# │   └── preprocess.py

# │

# ├── .streamlit/

# │   └── config.toml

# │

# ├── main.ipynb

# ├── main.py

# ├── .env.example

# ├── .gitignore

# ├── requirements.txt

# ├── pyproject.toml

# └── README.md

# ```

# 

# \## Como executar o projeto

# 

# \### 1. Pré-requisitos

# 

# \- Python 3.11 ou superior.

# \- Pip instalado.

# \- Uma chave de API do OpenRouter para utilizar o assistente de IA.

# 

# \### 2. Clonar o repositório

# 

# ```bash

# git clone URL\_DO\_REPOSITORIO

# ```

# 

# Entre na pasta do projeto:

# 

# ```bash

# cd data-pilot-main

# ```

# 

# \### 3. Criar um ambiente virtual

# 

# ```bash

# python -m venv .venv

# ```

# 

# Ative o ambiente virtual no Windows:

# 

# ```powershell

# .venv\\Scripts\\activate

# ```

# 

# \### 4. Instalar as dependências

# 

# ```bash

# pip install -r requirements.txt

# ```

# 

# \### 5. Configurar a API do OpenRouter

# 

# Crie uma cópia do arquivo `.env.example` com o nome `.env`.

# 

# Configure as variáveis:

# 

# ```env

# OPENROUTER\_API\_KEY=sua\_chave\_aqui

# OPENROUTER\_MODEL=openrouter/free

# ```

# 

# A chave de API deve ser mantida em segredo e nunca deve ser publicada no GitHub.

# 

# \### 6. Preparar os dados

# 

# Execute o processo de ETL a partir da pasta raiz:

# 

# ```bash

# python -m src.preprocess

# ```

# 

# Esse processo realiza a leitura, limpeza, transformação e gravação dos dados tratados na pasta `data\_processed`.

# 

# \### 7. Iniciar o dashboard

# 

# Execute:

# 

# ```bash

# python -m streamlit run src/app.py

# ```

# 

# O Streamlit abrirá o dashboard no navegador.

# 

# \## Assistente de IA e Tool Calling

# 

# O assistente utiliza o OpenRouter para interpretar perguntas em linguagem natural e consultar os indicadores de vendas.

# 

# O projeto disponibiliza três ferramentas:

# 

# | Ferramenta | Funcionalidade |

# |---|---|

# | `sales\_summary` | Retorna os principais indicadores consolidados. |

# | `monthly\_revenue` | Retorna a receita de pedidos concluídos por mês. |

# | `cancellation\_rate` | Retorna a taxa de cancelamento. |

# 

# O modelo seleciona a ferramenta mais adequada de acordo com a pergunta do usuário.

# 

# O Python executa a função correspondente e retorna os resultados ao modelo, que formula uma resposta em português.

# 

# \*\*Regra do projeto:\*\* os cálculos são realizados em Python. A IA é responsável por interpretar e explicar os resultados, sem inventar métricas.

# 

# \## Notebook

# 

# O arquivo `main.ipynb` apresenta a análise exploratória dos dados, a inspeção das variáveis e as etapas de ETL (Extract, Transform, Load).

# 

# Também permite acompanhar a organização dos dados e os módulos utilizados no desenvolvimento do dashboard.

# 

# \## Objetivo

# 

# O DataPilot foi desenvolvido como projeto prático de análise de dados com Python e inteligência artificial, integrando tratamento de dados, cálculo de indicadores, visualização e interação em linguagem natural.

