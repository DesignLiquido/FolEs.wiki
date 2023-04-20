O modificador FolEs `mesclar-fundo` define como as imagens de fundo de um elemento devem **se misturar entre si e com a cor de fundo** do elemento.

# Sintaxe

```foles
/* Valores específicos */
mesclar-fundo: normal;
mesclar-fundo: multiplicar;
mesclar-fundo: sobrepor;
mesclar-fundo: alternar;
mesclar-fundo: escurecer;
mesclar-fundo: clarear;
mesclar-fundo: subexposição;
mesclar-fundo: contraste;
mesclar-fundo: luz-forte;
mesclar-fundo: luz-fraca;
mesclar-fundo: diferença;
mesclar-fundo: excluir;
mesclar-fundo: espaçar;
mesclar-fundo: matiz;
mesclar-fundo: saturar;
mesclar-fundo: mesclar-cor;
mesclar-fundo: luminosidade;

/* Dois valores, sendo um para cada fundo */
mesclar-fundo: escurecer, luminosidade;

/* Valores globais */
mesclar-fundo: herdar;
mesclar-fundo: inicial;
mesclar-fundo: reverter;
mesclar-fundo: reverter-camada;
mesclar-fundo: desarmar;

```

# Tradução para CSS

`mesclar-fundo` é traduzido para [`background-blend-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-blend-mode).