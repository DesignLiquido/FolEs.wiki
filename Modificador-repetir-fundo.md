O modificador FolEs `repetir-fundo` define **como** as imagens de fundo **são repetidas**. Uma imagem de fundo pode ser repetida ao longo dos eixos **horizontal e vertical**, ou não ser repetida.

# Sintaxe

```foles
/* Valores específicos */
repetir-fundo: repetir-horizontal;
repetir-fundo: repetir-vertical;
repetir-fundo: repetir;
repetir-fundo: espaçar;
repetir-fundo: completar;
repetir-fundo: não-repetir;

/* Sintaxe de dois valores: horizontal | vertical */
repetir-fundo: repetir espaçar;
repetir-fundo: repetir repetir;
repetir-fundo: completar espaçar;
repetir-fundo: não-repetir completar;

/* Valores globais */
repetir-fundo: herdar;
repetir-fundo: inicial;
repetir-fundo: reverter;
repetir-fundo: reverter-camada;
repetir-fundo: desarmar;

```

# Tradução para CSS

`repetir-fundo` é traduzido para [`background-repeat`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-repeat).