# Seja bem vindo a Wiki da Psiquito!
Nesta wiki iremos detalhar quais tecnologias de data science utilizamos para prestar os serviços de nossa assistente virtual.
![Psiquito](https://lh4.googleusercontent.com/Fa9gDVtzl-syqeshzH8FsdNwQ_ZkuJPSR2IY3OsloyILEjbIRpn8z6B74DTMi6H_Sm-qZfS4ZS5kc5Qb_4fU=w1366-h625)
## Recomendador de mudança de hábitos - FP Growth

### Frequent Pattern Growth algorithm
Depende de um algoritmo previamente que será responsável por obter os aspectos mais relevantes para nossa analise. Algoritmo esse que é chamado de [Apriori](https://towardsdatascience.com/the-apriori-algorithm-5da3db9aea95).

Feito essa primeira etapa, o algoritmo de Frequent Pattern monta uma arvore de dependencias; com a base de dados contendo os aspectos mais relevantes relacionados aos hábitos, detectados do paciente. Tendo em memórias esses dados devidamente ordenados, faremos uma análise de sua relevância e correlação com os hábitos que melhor se encaixam em seu perfil comportamental.

![fp growth tree](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/09/FP-Tree.png)
## Detector de Anomalias Comportamentais
### SVN (Support Vector Machine)
Algoritmo implementado apartir da analise de uma base de dados previamente elaborada e revisada.
Primeiramente, devemos traçar uma divisão entre os dados que melhor se distinguem dentre si no hiperplano. Dessa forma, utilizamos várias associações binárias dos dados para segregar os aspectos detectados dos pacientes por meio da assistente virtual.

Utilizando o hiperplano (reta que separa os dados em um gráfico) podemos determinar qual o nível de proximidade de determinadas tendencias e quão próximas estão de comportamentos pouco salutares. 

![SVN](https://files.ai-pool.com/a/ef3110c85caab3175a2e07de780854cb.png)

## Classificação de Sentimentos Através de Desenhos de Crianças
### Redes neurais Convolucionais
Trata-se de um algorimo onde analisamos uma determinada imagem e conseguimos atribuir peso a aspectos específicos. Com essa tecnologia é possível ensinar a máquina determinados padrões indicando, por exemplo, quais imagens é possível identificar um carro. Com um bom treinamento, a própria IA (Inteligência Artificial) será capaz de distinguir um carro eventualmente.

No caso da Psiquito, utilizamos a mesma capacidade de aprendizado para apresentar desenhos das crianças que utilizam a assistente para identificar sentimentos. Assim, podemos ser mais sensíveis e intencionais em abordagens com essas; podendo ser um importante aliado em terapia.

![Desenho](https://metamorfoseexpressiva.files.wordpress.com/2016/05/construc3a7c3a3o.jpg)
