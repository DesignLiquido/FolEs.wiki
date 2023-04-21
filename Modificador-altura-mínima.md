O modificador FolEs `altura-mínima` define a altura mínima de um elemento. Dessa forma, o valor da propriedade `altura` nunca será menor do que o valor especificado para esse modificador.

# Sintaxe

```foles
/* Valores de comprimento */
altura-mínima: 3.5em;

/* Valores percentuais */
altura-mínima: 10%;

/* Valores específicos */
altura-mínima: conteúdo-máximo;
altura-mínima: conteúdo-mínimo;
altura-mínima: auto;

/* Valores globais */
altura-mínima: herdar;
altura-mínima: inicial;
altura-mínima: reverter;
altura-mínima: reverter-camada;
altura-mínima: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `altura-mínima`;
- `altura-minima`;

# Tradução para CSS

`altura-mínima` é traduzido para [`min-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-height).