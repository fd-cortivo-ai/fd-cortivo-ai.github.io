---
title: CAIP
description: Interface gráfica que configura, compila, roda e mostra os resultados dos programas da plataforma.
weight: 1
tags_tech: [Python, wxPython, interface gráfica]
---

**CAIP**: Cortivo AI Platform.

## O que faz

O CAIP é uma janela única, em Python com wxPython, com uma aba para cada programa:

| Aba | Função |
|---|---|
| CSSPP | Configura, compila e roda o [CSSPP](../csspp/) (SOM / SuperSOM) |
| SOM graphics | Gráficos dos resultados do CSSPP |
| CMLPP-OMP | Configura, compila e roda o [CMLPP-OMP](../cmlpp-omp/) |
| OMP graphics | Gráficos dos resultados do CMLPP-OMP |
| CMLPP-MPI | Configura, compila e roda o [CMLPP-MPI](../cmlpp-mpi/) |
| MPI graphics | Gráficos dos resultados do CMLPP-MPI |
| Benchmark | Encontra o compilador, o OpenMP e o bloco mais rápidos na máquina |

## Recursos

- Lê e grava o `parameters.txt` de cada programa e só grava quando a configuração passa nas mesmas regras de validação do programa em Fortran.
- Compila com o compilador e as opções escolhidos (gfortran, ifx ou nvfortran) e acompanha a execução.
- Aba **Benchmark** (CSSPP e CMLPP-OMP):
  - verifica quais compiladores estão instalados e compila cada um em modo release;
  - calibra o tamanho do teste;
  - mede as combinações de threads e afinidade do OpenMP e, na CPU, o tamanho do bloco;
  - deixa a aba configurada com a opção mais rápida.

  Tudo isso roda numa pasta separada e não toca nos dados nem nos resultados do usuário.

<p class="note">O código-fonte ainda não está publicado.</p>
