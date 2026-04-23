# Pré-processamento de Dados: Matrículas Recife 2024

Este repositório contém um notebook Jupyter (ou Colab) que demonstra o processo de pré-processamento de dados de matrículas escolares da cidade do Recife para o ano de 2024.

## Visão Geral
O objetivo deste projeto é limpar e preparar um conjunto de dados brutos de matrículas, aplicando uma série de transformações para garantir a qualidade e a padronização dos dados, tornando-os adequados para análises posteriores.

## Conjunto de Dados
O conjunto de dados utilizado, `326b7fb6-90af-46d9-b342-a9c8fa6a706c.csv`, contém informações sobre matrículas escolares no Recife. O arquivo é lido no formato CSV, utilizando `;` como delimitador e `latin1` como encoding.

## Atividades de Pré-processamento
O notebook executa as seguintes etapas principais de pré-processamento:

1.  **Leitura dos Dados**: Carrega o arquivo CSV em um DataFrame do pandas.
2.  **Análise de Qualidade**: Verifica a existência de valores ausentes e linhas duplicadas para entender a integridade inicial dos dados.
3.  **Execução das 4 Atividades de Pré-processamento:**
    *   **Atividade 1: Remoção de Colunas Irrelevantes**: Identifica e remove colunas que não são necessárias para as análises futuras (`unidade_ensino_codigo`, `estudante_codigo`, `turma_codigo`).
    *   **Atividade 2: Tratamento de Valores Nulos (Filiação)**: Preenche valores nulos nas colunas de filiação (`filiacao1`, `filiacao2`) com a string 'NÃO INFORMADO'.
    *   **Atividade 3: Padronização de Strings**: Converte o texto em colunas como nome da unidade de ensino, nome do estudante e bairro para letras maiúsculas e remove espaços em branco extras, garantindo consistência.
    *   **Atividade 4: Conversão de Tipagem (Datas)**: Converte a coluna `data_nascimento` para o tipo `datetime`, tratando erros de conversão com `errors='coerce'` para evitar interrupções.

## Como Usar
Para reproduzir a análise, siga os passos:

1.  **Clone o Repositório**: `git clone <URL_DO_SEU_REPOSITORIO>`
2.  **Baixe o Conjunto de Dados**: Certifique-se de que o arquivo `326b7fb6-90af-46d9-b342-a9c8fa6a706c.csv` esteja disponível no caminho especificado dentro do notebook (ou atualize o `path_csv`).
3.  **Abra o Notebook**: Execute o notebook em um ambiente como Google Colab ou Jupyter Notebook.
4.  **Execute as Células**: Siga a execução das células para observar o processo de pré-processamento e os resultados intermediários.
