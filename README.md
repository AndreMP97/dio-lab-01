# Projeto Machine Learning no Azure AI

- Aceda ao [Azure AI](https://ml.azure.com)
- Crie ou seleccione um **workspace** já existente
- No menu lateral, clique em **ML automatizado**

## Criação do modelo
- Clique em **Novo trabalho de ML Automatizada**
- Deixe o nome da tarefa pré-populado
- Coloque como nome da nova experimentação **mslearn-bike-rental**
- Coloque na descrição **Automated machine learning for bike rental prediction**
- Clique seguinte e coloque o tipo de tarefa como **Regressão**
- Clique em **Criar** para adicionar os dados
  - Coloque no nome **bike-rentals**
  - Coloque na descrição **Historic bike rental data**
  - Confirme que o tipo é **Tabela (mltable)** e clique seguinte
 - Escolha a origem dos recursos de dados como **De ficheiros locais**
   - Escolha o **workspaceblobstore**
   - Descarregue este [ficheiro](https://aka.ms/bike-rentals)
   - Faça o unzip para um diretório local e faça upload dessa pasta
   - Crie os dados
- Selecione os dados criados e clique **Seguinte**
- Nas definições de tarefa:
  - Coloque na coluna de destino **rentals (Integer)**
  - Clique em **Ver definições de configuração adicionais**, confirme que a métrica principal é **NormalizedRootMeanSquaredError** e desmarque **Explicar o melhor modelo** e **Utilizar todos os modelos suportados**
  - Nos modelos permitidos coloque **Random Forest** e **LightGBM** e guarde
- Clique em limites:
  - Coloque 3 em **Número máximo de avaliações**, **Máximo de avaliações simultâneas** e **Máximo de nós**
  - Coloque 0.085 em **Limiar de pontuação de métrica**
  - Coloque 15 em **Tempo limite da experimentação (minutos)** e **Tempo limite de iteração (minutos)**
  - Selecione **Ativar cessação antecipada**
- No tipo de validação coloque **Divisão de validação de preparação** e confirme que a percentagem é 10
- Clique em seguinte, não altere nenhuma opção e clique seguinte novamente
- Submeta a tarefa de preparação e aguarde que o modelo termine

## Ficheiros neste repositório
- `readme.md`: Descrição passo a passo do projeto.
