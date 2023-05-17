O modificador FolEs `largura-mínima` define a largura mínima de um elemento. Isso evita que o [valor usado](https://developer.mozilla.org/en-US/docs/Web/CSS/used_value) da propriedade [`largura`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura) fique menor que o valor especificado nesse modificador.


# Sintaxe

```foles
/* Valores de comprimento */
largura-mínima: 3.5em;

/* Valores percentuais */
largura-mínima: 75%;

/* Valores específicos */
largura-mínima: nenhuma;
largura-mínima: conteúdo-máximo;
largura-mínima: conteúdo-mínimo;

/* Valores globais */
largura-mínima: herdar;
largura-mínima: inicial;
largura-mínima: reverter;
largura-mínima: reverter-camada;
largura-mínima: desarmar;
```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `largura-mínima`
- `largura-minima`

# Tradução para CSS

`largura-mínima` é traduzido para [`min-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-width).