O modificador FolEs `escala` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que permite especificar **transformações de escala** individualmente e independentemente da propriedade `transformar`. Isso mapeia melhor o uso típico da interface do usuário e evita a necessidade de lembrar a ordem exata das funções de transformação a serem especificadas no valor da propriedade `transformar`.

# Sintaxe

```foles
/* Valores específicos */
escala: nenhuma;

/* Valores simples */
escala: 2; /* valores superiores a 1 ou 100% farão o elemento crescer */
escala: 50%; /* valores inferiores a 1 ou 100% farão o elemento diminuir */

/* Dois valores */
escala: 2 0.5;

/* Três valores */
escala: 200% 50% 200%;

/* Valores globais */
escala: herdar;
escala: inicial;
escala: reverter;
escala: reverter-camada;
escala: desarmar;

```

# Tradução para CSS

`escala` é traduzido para [`scale`](https://developer.mozilla.org/en-US/docs/Web/CSS/scale).