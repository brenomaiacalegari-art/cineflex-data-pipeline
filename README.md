# CineFlex Data Pipeline 🎬🍟

Este projeto simula a arquitetura e o pipeline de dados de uma plataforma de streaming (CineFlex). O objetivo principal é estruturar o fluxo de dados desde o cadastro do usuário e logs de visualização até a validação de regras de negócio (como classificação indicativa) antes de salvar os dados para análise.

## 🛠️ Tecnologias Utilizadas
* **Modelagem de Dados:** Draw.io (Modelo Entidade-Relacionamento)
* **Arquitetura de Armazenamento:** Conceito de Data Lake (Landing, Processing e Curated Zones)
* **Processamento de Dados:** Python e DuckDB (Banco de dados analítico local)
* **Ambiente de Desenvolvimento:** Google Colab

## 📐 Arquitetura do Projeto

### 1. Modelagem Lógica (Banco de Dados)
Abaixo está o modelo relacional planejado para suportar o cruzamento de informações entre usuários, filmes e o histórico de exibições:

![Modelo Lógico](./docs/modelo_logico.png)

### 2. Fluxo do Data Lake
Os dados brutos do aplicativo chegam em formato JSON e passam pelas seguintes etapas:
1. **Landing Zone:** Recebimento dos arquivos brutos (`usuario_1.json` e `view_1.json`) sem tratamento.
2. **Processing Zone:** O motor DuckDB realiza o JOIN das tabelas e valida a idade do usuário contra a classificação indicativa do filme.
3. **Curated Zone:** Apenas os registros aprovados ganham o sinal verde e são exportados em formato analítico (`historico_limpo.csv`).

## 🚀 Como Executar o Pipeline
1. Clone este repositório.
2. Faça o upload do notebook `pipeline_cineflex.ipynb` no Google Colab.
3. Certifique-se de carregar os arquivos da `landing_zone` no ambiente.
4. Execute as células para processar os dados e gerar o relatório final na pasta `curated`.
