O modificador FolEs `largura-coluna` define **a largura da coluna em um layout de várias colunas**. O contêiner terá quantas colunas couberem sem que nenhuma delas tenha largura menor que o valor. Se a largura do contêiner for mais estreita que o valor especificado, a largura da coluna única será menor que a largura da coluna declarada.

# Sintaxe

```foles
/* Valores específicos */
largura-coluna: auto;

/* Valores de comprimento */
largura-coluna: 60px;
largura-coluna: 15.5em;
largura-coluna: 3.3vw;

/* Valores globais */
largura-coluna: herdar;
largura-coluna: inicial;
largura-coluna: reverter;
largura-coluna: reverter-camada;
largura-coluna: desarmar;

```

# Tradução para CSS

`largura-coluna` é traduzido para [`column-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-width).