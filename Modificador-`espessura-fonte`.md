O modificador FolEs `espessura-fonte` define a espessura (ou negrito) da fonte de um texto. As espessuras disponíveis dependem do que está definido no momento.

# Sintaxe

```foles
/* Valores específicos */
espessura-fonte: normal;
espessura-fonte: negrito;
espessura-fonte: mais-clara;
espessura-fonte: mais-escura;

/* Valores numéricos específicos */
espessura-fonte: 100;
espessura-fonte: 200;
espessura-fonte: 300;
espessura-fonte: 400; /* normal */
espessura-fonte: 500;
espessura-fonte: 600;
espessura-fonte: 700; /* negrito */
espessura-fonte: 800;
espessura-fonte: 900;

/* Valores globais */
espessura-fonte: herdar;
espessura-fonte: inicial;
espessura-fonte: reverter;
espessura-fonte: reverter-camada;
espessura-fonte: desarmar;

```

# Tradução para CSS

`espessura-fonte` é traduzido para [`font-weight`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight).