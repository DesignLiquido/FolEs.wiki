O modificador FolEs `coordenadas` permite **especificar transformações de tradução de modo individual**, independentemente da propriedade. Isso mapeia melhor o uso típico da interface do usuário e evita a necessidade de lembrar a ordem exata das funções de transformação a serem especificadas na propriedade `transformar`.

# Sintaxe

```foles
/* Valores específicos */
coordenadas: nenhuma;

/* Valores unitários */
coordenadas: 100px;
coordenadas: 50%;

/* Dois valores */
coordenadas: 100px 200px;
coordenadas: 50% 105px;

/* Três valores */
coordenadas: 50% 105px 5rem;

/* Valores globais */
coordenadas: herdar;
coordenadas: inicial;
coordenadas: reverter;
coordenadas: reverter-camada;
coordenadas: desarmar;

```

# Tradução para CSS

`coordenadas` é traduzido para [`translate`](https://developer.mozilla.org/en-US/docs/Web/CSS/translate).