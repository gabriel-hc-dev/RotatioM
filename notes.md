# Anotações do Projeto

## MVP Inicial

Mapa: Mirage

Posição inicial: A Default

Destino: L

A primeira versão do projeto irá comparar duas rotas predefinidas.

## Nós Iniciais

* A Default
* Caixa de Fogo
* Ligação
* Meio
* Passagem
* L
* Jungle
* Janelão

## Arestas Iniciais

* A Default -> Ligação
* Ligação -> Meio
* Meio -> Passagem
* Passagem -> L
* A Default -> Caixa de Fogo
* Caixa de Fogo -> Jungle
* Jungle -> Janelão
* Janelão -> L

## Dados das Arestas

Inicialmente, cada aresta armazenará:

* nó de origem;
* nó de destino;
* tempo de movimentação em segundos.

## Comparação Inicial de Rotas

Rota 1:

```text
A Default -> Ligação -> Meio -> Passagem -> L
```

Rota 2:

```text
A Default -> Caixa de Fogo -> Jungle -> Janelão -> L
```

## Perguntas em Aberto

* Onde exatamente cada nó começa e termina?
* O jogador deve sempre estar com a faca na mão?
* Quantas medições devem ser feitas para cada aresta?
* O projeto deve usar a média ou a mediana dos tempos?
* O jogador poderá usar pulos durante as medições?
* As rotas deverão ser medidas nos dois sentidos?
* Os tempos serão registrados manualmente ou por vídeo/demo?

## Próxima Etapa

Definir com precisão a posição de cada nó no mapa.

Cada nó deverá representar um ponto específico e reproduzível, para que as medições sejam feitas sempre da mesma forma.

Exemplo:

```text
Nó: Caixa de Fogo

Definição:
Ponto no chão ao lado da Caixa de Fogo, utilizando uma referência visual fixa para definir onde a medição começa ou termina.
```

Depois que os pontos forem definidos, será possível criar um método consistente para medir o tempo de cada aresta.
