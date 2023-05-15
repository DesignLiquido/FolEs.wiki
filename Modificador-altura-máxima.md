O modificador FolEs `altura-máxima` define **a altura máxima de um elemento**. Dessa forma, o valor da propriedade [`altura`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-altura) nunca será maior do que o valor especificado para esse modificador.

# Sintaxe

```foles
/* Valores de comprimento */
altura-máxima: 3.5em;

/* Valores percentuais */
altura-máxima: 75%;

/* Valores específicos */
altura-máxima: conteúdo-máximo;
altura-máxima: conteúdo-mínimo;
altura-máxima: nenhuma;

/* Valores globais */
altura-máxima: herdar;
altura-máxima: inicial;
altura-máxima: reverter;
altura-máxima: reverter-camada;
altura-máxima: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `altura-máxima`
- `altura-maxima`

# Tradução para CSS

`altura-máxima` é traduzido para [`max-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/max-height).