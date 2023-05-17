O modificador FolEs `largura-máxima` define a largura máxima de um elemento. Isso evita que o [valor usado](https://developer.mozilla.org/en-US/docs/Web/CSS/used_value) da propriedade [`largura`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura) fique maior que o valor especificado nesse modificador.


# Sintaxe

```foles
/* Valores de comprimento */
largura-máxima: 3.5em;

/* Valores percentuais */
largura-máxima: 75%;

/* Valores específicos */
largura-máxima: nenhuma;
largura-máxima: conteúdo-máximo;
largura-máxima: conteúdo-mínimo;

/* Valores globais */
largura-máxima: herdar;
largura-máxima: inicial;
largura-máxima: reverter;
largura-máxima: reverter-camada;
largura-máxima: desarmar;
```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `largura-máxima`
- `largura-maxima`

# Tradução para CSS

`largura-máxima` é traduzido para [`max-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width).