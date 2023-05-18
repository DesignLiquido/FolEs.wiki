O modificador FolEs `recortar` define **a parte visível** de um elemento. A propriedade se aplica apenas a elementos absolutamente posicionados — ou seja, elementos cuja propriedade [`posição`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o) possua o valor `absoluta` ou `fixa`.

# Sintaxe

```foles
/* Valores específicos */
recortar: auto;

/* Valores de forma */
recortar: rect(1px, 10em, 3rem, 2ch);

/* Valores globais */
recortar: herdar;
recortar: inicial;
recortar: reverter;
recortar: reverter-camada;
recortar: desarmar;

```

# Tradução para CSS

`recortar` é traduzido para [`clip`](https://developer.mozilla.org/en-US/docs/Web/CSS/clip).