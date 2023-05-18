O modificador FolEs `ordem-pintura`  permite controlar **a ordem** na qual o preenchimento e os marcadores de pintura do conteúdo do texto e das formas são desenhados.

# Sintaxe

```foles
/* Valores específicos */
ordem-pintura: normal;
ordem-pintura: traçado;
ordem-pintura: preencher;
ordem-pintura: marcadores;

/* Múltiplos valores */
ordem-pintura: traçado preencher;

/* Valores globais */
ordem-pintura: herdar;
ordem-pintura: inicial;
ordem-pintura: reverter;
ordem-pintura: reverter-camada;
ordem-pintura: desarmar;

```

# Tradução para CSS

`ordem-pintura` é traduzido para [`paint-order`](https://developer.mozilla.org/en-US/docs/Web/CSS/paint-order).