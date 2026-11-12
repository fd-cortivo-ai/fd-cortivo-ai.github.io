---
title: CSSPP
description: Mapas auto-organizáveis (SOM e SuperSOM) com agrupamento, em Fortran, para CPU e GPU.
weight: 2
tags_tech: [Fortran, OpenMP, CUDA, SOM]
---

**CSSPP**: Cortivo Super SOM Parallel Program

## O que faz

O CSSPP treina mapas auto-organizáveis de Kohonen (SOM) e SuperSOM, que combina dois conjuntos de atributos no mesmo mapa, com um peso para cada conjunto. Depois do treino, agrupa os neurônios do mapa e as amostras e indica o melhor número de grupos.

## Recursos

- **Treino:**
  - em lote (batch), com decaimento linear ou exponencial da taxa de aprendizado e do raio de vizinhança;
  - ou em lote puro, o batch clássico de Kohonen.
- **Mapa:**
  - grade hexagonal ou quadrada;
  - tamanho escolhido por regras empíricas (por exemplo, a de Vesanto) ou informado pelo usuário.
- **Normalização** z-score ou min-max, U-matrix e contagem de acertos (hits) por neurônio.
- **K-means** sobre os pesos do mapa e sobre os dados, com inicialização k-means++ e algoritmo de Lloyd.
- **Agrupamento hierárquico** sobre os pesos, com os métodos de ligação do `hclust` do R (ward.D, ward.D2, single, complete, average e outros) e várias distâncias (euclidiana, Manhattan, Canberra, cosseno e outras).
- **Escolha do número de grupos** pelos índices silhouette, Calinski-Harabasz e Davies-Bouldin, com as mesmas definições do scikit-learn.
- **Resultados reprodutíveis:** com o mesmo número de threads, a mesma configuração dá o mesmo resultado em toda execução.

## Desempenho

- **CPU (gfortran ou ifx):**
  - OpenMP;
  - a busca do neurônio vencedor (BMU) é vetorizada em blocos de amostras, sem montar a matriz de distâncias.
- **GPU (nvfortran):**
  - kernel CUDA próprio em tiles, em precisão simples;
  - as amostras ficam na placa e, a cada época, só os pesos sobem para a GPU.

## Créditos

O agrupamento hierárquico segue o `hclust.f` de F. Murtagh (1986, 1991), com as modificações feitas para o R por Ross Ihaka, Fritz Leisch e Martin Maechler.

<p class="note">O código-fonte ainda não está publicado.</p>
