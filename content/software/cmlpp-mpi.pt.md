---
title: CMLPP-MPI
description: A mesma rede MLP do CMLPP, com o treino distribuído em cluster por MPI e OpenMP.
weight: 4
tags_tech: [Fortran, MPI, OpenMP, OpenBLAS, MLP]
---

**CMLPP**: Cortivo Multi Layer Perceptron Program. Versão para cluster, com MPI.

## O que faz

O CMLPP-MPI é a versão do [CMLPP-OMP](../cmlpp-omp/) para várias máquinas. A rede, o otimizador L-BFGS-B e a parada antecipada são os mesmos. Os padrões de treino são divididos entre os processos MPI e cada processo calcula a sua parte do erro e do gradiente.

## Recursos

- **Paralelismo híbrido:** MPI entre as máquinas e OpenMP dentro de cada uma.
- **Configuração e otimizador:** o processo 0 lê a configuração, envia para os demais e conduz o otimizador.
- **Divisão dos padrões** em blocos contíguos, o mais equilibrada possível.
- **Detecção do cache por nó:** no modo BLAS (DGEMM), cada processo lê o cache da sua própria máquina e escolhe o seu bloco, o que permite misturar computadores diferentes no mesmo cluster.
- **Arquiteturas:** perfis de compilação para Intel Core i7, AMD, Xeon e para o cluster completo.
- **Registros:** log da execução e histórico das iterações em arquivo, um por modelo.

## Créditos

O otimizador é o L-BFGS-B 3.0 de J. Nocedal e J. L. Morales, na versão modernizada por Jacob Williams (2023), sob a licença BSD de 3 cláusulas.

<p class="note">O código-fonte ainda não está publicado.</p>
