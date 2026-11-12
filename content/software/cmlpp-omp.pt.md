---
title: CMLPP-OMP
description: Rede neural MLP treinada pelo L-BFGS-B, em Fortran, para CPU (OpenMP e BLAS) e GPU.
weight: 3
tags_tech: [Fortran, OpenMP, OpenBLAS, cuBLAS, MLP]
---

**CMLPP**: Cortivo Multi Layer Perceptron Program. Versão para uma máquina, com OpenMP e GPU.

## O que faz

O CMLPP-OMP treina e avalia redes perceptron de múltiplas camadas (MLP) com uma camada oculta e várias entradas e saídas. O otimizador é o quasi-Newton L-BFGS-B, com limites nos pesos.

## Recursos

- **Ativação** da camada oculta: tangente hiperbólica (TAN), sigmoide (SIG) ou LOG. A saída é linear.
- **Inclinação adaptativa (slope)** das funções de ativação, opcional, otimizada junto com os pesos e dentro de limites.
- **Padrões** divididos aleatoriamente em treino, validação e teste, ou lidos de arquivos separados, com normalização das entradas e das saídas.
- **Parada antecipada** pela validação cruzada: o treino volta ao último ponto aceito pelo otimizador.
- **Registros:** histórico das iterações e log da execução em arquivo, um por modelo.

## Desempenho

- **CPU, OpenMP:** cálculo direto, padrão a padrão.
- **CPU, BLAS:**
  - passos para frente e para trás em blocos de padrões com DGEMM (OpenBLAS);
  - bloco automático pelo cache L2 da máquina;
  - somas determinísticas.
- **GPU (nvfortran):**
  - DGEMM no cuBLAS, em precisão dupla, ou precisão mista (FP32 com somas em FP64) para exploração rápida;
  - reduções determinísticas: a mesma configuração dá o mesmo resultado bit a bit;
  - verificação do gradiente da GPU contra o da CPU.

## Créditos

O otimizador é o L-BFGS-B 3.0 de J. Nocedal e J. L. Morales, na versão modernizada por Jacob Williams (2023), sob a licença BSD de 3 cláusulas.

<p class="note">O código-fonte ainda não está publicado.</p>
