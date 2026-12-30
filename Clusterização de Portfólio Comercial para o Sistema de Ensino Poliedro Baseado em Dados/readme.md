# Clusterização de Portfólio Comercial — Sistema de Ensino Poliedro

Modelo para apoiar o planejamento comercial: estima quais escolas privadas têm maior afinidade com o Sistema de Ensino Poliedro e as distribui entre consultores, buscando menos deslocamento e um potencial mínimo de venda para cada carteira.

Trabalho em grupo da disciplina *Resolução de Problemas via Modelagem Matemática*, do Programa de Pós-Graduação em Pesquisa Operacional ITA/UNIFESP (2025).

> **Sobre os dados:** por serem sensíveis, os dados internos do cliente e as bases e a alocação final não são publicadas. O repositório traz o código das análises e o relatório do trabalho.

## Problema

A divisão de carteiras e rotas dependia principalmente do conhecimento empírico da gestão comercial, o que podia gerar desequilíbrio de carga e de potencial de venda entre consultores.

## Solução

1. **Preparação dos dados:** integração do Censo Escolar 2024 e dos Microdados do ENEM 2024 (INEP) com informações comerciais; filtragem das escolas privadas de interesse; criação de indicadores sintéticos (de 426 variáveis para 21).
2. **Geocodificação:** conversão de CEPs e endereços em coordenadas, com a AwesomeAPI e cache local.
3. **Afinidade (lookalike):** imputação, padronização, PCA e One-Class SVM treinado com o perfil das escolas já clientes.
4. **Alocação:** Programação Linear Inteira Mista (PuLP + HiGHS), minimizando a distância total, com um consultor por escola no máximo e um piso de potencial de venda por consultor.

## Resultados

- Base pública filtrada de 215.545 instituições para 37.178 escolas.
- Problema com cerca de 1,2 milhão de variáveis de decisão.
- Cenários de cobertura de 10%, 30% e 95%: com cobertura menor, o modelo prioriza escolas de maior potencial.
- No cenário analisado de 30%, o potencial total ficou muito próximo entre os consultores comparados.

## Relatório completo

A fundamentação, a metodologia e os resultados completos estão em [Trabalho final - 2.pdf](<Trabalho final - 2.pdf>).

## Tecnologias

Python, scikit-learn, PuLP, HiGHS e geopy.

## Estrutura

| Item | Conteúdo |
|---|---|
| `notebooks/` | Notebooks das análises |
| `solvers/` | Código de otimização |
| `utils/` | Funções auxiliares |
| `app.py` | Aplicação do projeto |
| `requirements.txt` | Dependências |

## Instalação

```bash
pip install -r requirements.txt
```

A execução completa depende de dados que não são distribuídos.

## Equipe

Gabriel Adiron Ribeiro, Guilherme de Almeida Ferracini, Gustavo Guardia dos Santos Prado, Jardel Ferreira dos Santos e Kadem Gabriel Aídar.
