O modificador FolEs `inserção` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que corresponde às propriedades `superior`, `direita`, `inferior` e `esquerda`.


# Sintaxe

```foles
/* Valores de comprimento */
inserção: 10px; /* valor referente a todos os lados */
inserção: 4px 8px; /* superior e inferior | direita e esquerda */
inserção: 5px 15px 10px; /* superior | direita e esquerda | inferior*/
inserção: 2.4em 3em 3em 3em; /* superior | direita | inferior | esquerda */

/* Valores percentuais */
inserção: 10% 5% 5% 5%;

/* Valores específicos */
inserção: auto;

/* Valores globais */
inserção: herdar;
inserção: inicial;
inserção: reverter;
inserção: reverter-camada;
inserção: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* `início-inserção-em-linha`;
* `inserção-em-linha-fim`;


# Tradução para CSS

`inserção` é traduzido para [`inset`](https://developer.mozilla.org/en-US/docs/Web/CSS/inset).