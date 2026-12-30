
# K-Means em Arquiteturas Paralelas: OpenMP, MPI e CUDA

Implementação e análise de desempenho do K-Means unidimensional em C, comparando versões paralelas com uma versão sequencial de referência.

Trabalho desenvolvido na UNIFESP (ICT).

## Etapas

O trabalho foi dividido em 3 etapas, cada uma relacionada a um paradigma de programação paralela:

| Etapa | Paradigma | O que foi feito |
|---|---|---|
| 1 | **OpenMP** (memória compartilhada) | Paralelização com threads, redução do SSE e vetores locais por thread para diminuir a disputa por travas |
| 2 | **MPI** (memória distribuída) | Divisão dos dados entre processos (`MPI_Scatter`) e consolidação das somas com `MPI_Allreduce` |
| 3 | **CUDA** (GPU) | Atribuição e acumulação em kernels na GPU, com operações atômicas; médias calculadas na CPU |

## Resultados

| Versão | Melhor speedup | Cenário |
|---|---|---|
| OpenMP | 2,80× | N = 10⁷, K = 32, 8 threads |
| MPI | 1,38× | N = 10⁷, K = 180, 4 processos |
| CUDA | 20,79× | N = 10⁷, K = 180, 256 threads por bloco |

Os cenários e ambientes são diferentes, então os valores não formam uma comparação direta.

- Em problemas pequenos, a versão CUDA foi mais lenta que a sequencial, pelo custo de alocação e transferência de dados.
- No MPI, executado em uma única máquina, houve ganho apenas com K = 180.
- Os centróides e o SSE das versões paralelas foram validados contra a versão sequencial.

## Ambiente

- OpenMP e MPI: Intel Core i5-1135G7, 8 GB de RAM, WSL2
- CUDA: NVIDIA Tesla T4 (Google Colab), CUDA 12.4

## Relatório

Detalhes em [ENTREGA_FINAL_PCD.pdf](<ENTREGA_FINAL_PCD.pdf>).
