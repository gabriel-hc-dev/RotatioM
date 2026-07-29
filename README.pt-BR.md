[English](README.md)
# RotatioM

O RotatioM é um projeto de análise de rotas no CS2 que utiliza algoritmos de grafos para comparar caminhos entre diferentes posições de um mapa.

A ideia principal é representar partes de um mapa do CS2 como um grafo ponderado, no qual posições relevantes se tornam vértices e os movimentos possíveis entre elas se tornam arestas.

O peso de cada aresta representa o tempo necessário para se deslocar entre duas posições.

## Objetivo do projeto

O objetivo do RotatioM é identificar rotas eficientes entre diferentes posições no CS2.

O projeto deverá ser capaz de comparar caminhos alternativos e determinar qual possui o menor tempo total de deslocamento.

## Protótipo inicial

O primeiro protótipo será desenvolvido em uma pequena região da Mirage.

O problema inicial é:

> Qual é a rota mais rápida da Default da A até o L?

Inicialmente, duas possíveis rotas serão comparadas:

```text
A Default -> Ligação -> Meio -> Passagem -> L
```

```text
A Default -> Caixa de Fogo -> Jungle -> Janelão -> L
```

Os nomes e as posições poderão ser ajustados durante os testes.

## Representação do grafo

O mapa será representado como um grafo ponderado.

* Os vértices representam posições relevantes do mapa.
* As arestas representam movimentos possíveis entre as posições.
* Os pesos das arestas representam o tempo de deslocamento em segundos.

## Definição do MVP

### Nó

Um nó representa uma posição (ou call) claramente definido no mapa.

Nós iniciais:

* Caverna
* A Default
* Caixa de Fogo
* Ligação
* Meio
* Passagem
* L
* Jungle
* Janelão

### Aresta

Uma aresta representa um caminho direto de movimentação entre dois nós registrados.

Para o MVP, cada aresta armazena:

* nó de origem;
* nó de destino;
* tempo de movimentação em segundos.

### Rascunho Inicial do Grafo

O primeiro grafo conterá duas rotas alternativas:

```text
A Default -> Ligação -> Meio -> Passagem -> L
```

```text
A Default -> Caixa de Fogo -> Jungle -> Janelão -> L
```

Essas rotas serão testadas manualmente antes que o grafo seja expandido.

## Comparação de rotas

O tempo total de uma rota será calculado pela soma dos pesos de todas as suas arestas.

Quando o grafo se tornar maior, um algoritmo de menor caminho, como o algoritmo de Dijkstra, poderá ser utilizado para encontrar automaticamente a rota mais rápida.

## Estrutura do projeto

```text
RotatioM/
├── data/
├── main.py
├── notes.md
├── README.md
└── README.pt-BR.md
```

### `main.py`

Contém a representação do grafo, os cálculos das rotas e os algoritmos de menor caminho.

### `data/`

Armazena as medições coletadas no jogo e as informações dos mapas.

### `notes.md`

Contém anotações de planejamento, definições das posições, métodos de teste e observações.

## Plano de desenvolvimento

### Fase 1 — Definição do modelo

* Escolher um mapa e uma pequena região.
* Definir as primeiras posições.
* Definir as possíveis conexões entre as posições.
* Utilizar o tempo de deslocamento como peso das arestas.

### Fase 2 — Coleta de dados

* Criar um método de teste repetível dentro do jogo.
* Medir cada deslocamento várias vezes.
* Registrar os resultados.
* Calcular o tempo médio de cada aresta.

### Fase 3 — Implementação do grafo

* Representar o grafo utilizando uma lista de adjacência.
* Adicionar os vértices, as arestas e os tempos de deslocamento.
* Calcular o tempo total de rotas previamente definidas.

### Fase 4 — Busca da rota mais rápida

* Implementar o algoritmo de Dijkstra.
* Selecionar uma posição de origem e uma posição de destino.
* Retornar a rota mais rápida e o seu tempo total.

### Fase 5 — Expansão do projeto

Possíveis melhorias futuras incluem:

* suporte para mais posições da Mirage;
* suporte para outros mapas;
* visualização gráfica do grafo;
* comparação de deslocamento utilizando armas diferentes;
* análise da consistência das rotas;
* penalidades para pulos difíceis ou movimentos arriscados;
* rotas separadas para Terroristas e Contraterroristas;
* interface interativa para selecionar as posições.

## Estado atual

O projeto está atualmente em sua fase inicial de planejamento e modelagem.

O primeiro objetivo é criar um pequeno grafo funcional contendo duas rotas alternativas entre a Default da A e o L, na Mirage.

## Tecnologias

A versão inicial utilizará:

* Python;
* grafos ponderados;
* listas de adjacência;
* algoritmo de menor caminho de Dijkstra;
* dados de movimentação coletados manualmente no CS2.

## Aviso

O RotatioM é um projeto educacional independente e não possui qualquer afiliação ou apoio da Valve Corporation.

Counter-Strike 2 e Mirage são marcas ou propriedades de seus respectivos proprietários.
