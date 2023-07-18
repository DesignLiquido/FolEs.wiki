O modificador FolEs `filtro-fundo` permite aplicar **efeitos gráficos como desfoque ou mudança de cor** na área atrás de um elemento. Como se aplica a tudo atrás do elemento, para ver o efeito, você deve tornar o elemento ou seu plano de fundo, pelo menos, parcialmente transparente.


# Sintaxe

```foles
/* Valores específicos */
filtro-fundo: nenhum;

/* Valores URL */
filtro-fundo: url(commonfilters.svg#filter); 

/* Valores globais */
filtro-fundo: herdar;
filtro-fundo: inicial;
filtro-fundo: reverter;
filtro-fundo: reverter-camada;
filtro-fundo: desarmar;

```

# Tradução para CSS

`filtro-fundo` é traduzido para [`backdrop-filter`](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter).