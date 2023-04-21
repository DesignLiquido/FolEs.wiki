O modificador FolEs `girar` permite especificar transformações de rotação individualmente e independente da propriedade `transformar`. Isso mapeia melhor o uso típico da interface do usuário e evita a necessidade de lembrar a ordem exata das funções de transformação a serem especificadas na propriedade `transformar`.

# Sintaxe

```foles
/* Valores específicos */
girar: nenhum;

/* Valores de ângulo */
girar: 90deg;
girar: 0.25turn;
girar: 1.57rad;

/* Valores globais */
girar: herdar;
girar: inicial;
girar: reverter;
girar: reverter-camada;
girar: desarmar;

```

# Tradução para CSS

`girar` é traduzido para [`rotate`](https://developer.mozilla.org/en-US/docs/Web/CSS/rotate).