O modificador FolEs `variação-fonte-numérica` controla o uso de glifos alternativos para **números**, **frações** e **marcadores ordinais**.

# Sintaxe

```foles
/* Valores específicos */
variação-fonte-numérica: normal;
variação-fonte-numérica: ordinal;
variação-fonte-numérica: zero-cortado;
variação-fonte-numérica: números-alinhados;
variação-fonte-numérica: números-antigos;
variação-fonte-numérica: números-proporcionais;
variação-fonte-numérica: números-tabulares;
variação-fonte-numérica: frações-diagonais;
variação-fonte-numérica: frações-empilhadas;

/* Valores globais */
variação-fonte-numérica: herdar;
variação-fonte-numérica: inicial;
variação-fonte-numérica: reverter;
variação-fonte-numérica: reverter-camada;
variação-fonte-numérica: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `variação-fonte-numérica`
- `variacao-fonte-numerica`

# Tradução para CSS

`variação-fonte-numérica` é traduzido para [`font-variant-numeric`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric).