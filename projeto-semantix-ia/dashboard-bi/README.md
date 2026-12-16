# Dashboard de Indicadores Cardíacos (Power BI)

### Esta pasta contém o projeto do Power BI (Heartly.pbip) com a análise exploratória visual e os principais KPIs extraídos do conjunto de dados, além das bases necessárias para rodar o dashboard. Enquanto o modelo de IA foca em previsão, este dashboard foca em diagnóstico e compreensão do histórico dos pacientes.

## Objetivos da Análise
O dashboard foi desenhado para responder a perguntas críticas de negócio e saúde, tais como:

- Distribuição de Risco: Qual a porcentagem de pacientes analisados que apresentam alto risco cardíaco?

- Perfil Demográfico: Como a idade e o sexo influenciam na presença de doenças?

- Correlações Clínicas: Qual o impacto do colesterol e da pressão arterial na saúde do coração dos pacientes monitorados?

## Principais Visualizações
O relatório está dividido em seções estratégicas:

- Pacientes: os 918 pacientes da base, com a taxa de doença cardíaca (% do grupo) por tipo de dor no peito, faixa etária, angina no esforço e inclinação do ST, e filtros de faixa etária e sexo

- Previsões: o risco previsto para os 184 pacientes de teste, separado em grupos (baixo, médio e alto), a distribuição das probabilidades e a lista de pacientes do maior risco para o menor

- Modelo: as métricas no teste (ROC-AUC, recall, F1 e acurácia), a matriz de confusão em linguagem simples, os hiperparâmetros escolhidos e o peso de cada variável (média dos 3 modelos de base)

Redesenhado em dez/2026 (tema claro, taxas no lugar de somas, rótulos em português), junto com a correção do vazamento de dados descrita no README do projeto.

## Tecnologias e Ferramentas
- Ferramenta: Microsoft Power BI Desktop.

- Fonte de Dados: Todas as fontes estão na pasta "data", é necessário baixá-las para utilizar o dashboard

- Linguagem DAX: Utilizada para criação de medidas personalizadas e cálculos de taxas de variação.

## Como Visualizar
- Certifique-se de ter o Power BI Desktop instalado em sua máquina.

- Baixe esta pasta inteira (Heartly.pbip, Heartly.Report, Heartly.SemanticModel e data) e abra o arquivo Heartly.pbip.

- As consultas apontam para a pasta data em C:\Users\SERGIO\Desktop\ebac-ciencia-de-dados\... Em outra máquina, ajuste o caminho em Transformar dados > Configurações da fonte de dados e clique em Atualizar.