# Seja bem vindo a Wiki da Psiquito!
Nesta wiki iremos detalhar quais tecnologias de data science utilizamos para prestar os serviços de nossa assistente virtual.

## Recomendador de mudança de hábitos - FP Growth

### Frequent Pattern Growth algorithm
Depende de um algoritmo previamente que será responsável por obter os aspectos mais relevantes para nossa analise. Algoritmo esse que é chamado de [Apriori](https://towardsdatascience.com/the-apriori-algorithm-5da3db9aea95).

Feito essa primeira etapa, o algoritmo de Frequent Pattern monta uma arvore de dependencias; com a base de dados contendo os aspectos mais relevantes relacionados aos hábitos, detectados do paciente. Tendo em memórias esses dados devidamente ordenados, faremos uma análise de sua relevância e correlação com os hábitos que melhor se encaixam em seu perfil comportamental.