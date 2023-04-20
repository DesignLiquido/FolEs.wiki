O modificador FolEs `modo-escrita` define se as **linhas de texto** são dispostas **horizontal** ou **verticalmente**, bem como **a direção na qual os blocos progridem**. Quando definido para um documento inteiro, o valor deve ser especificado no elemento HTML raiz.

# Sintaxe

```foles
/* Valores específicos */
modo-escrita: horizontal;
modo-escrita: vertical-direita-esquerda;
modo-escrita: vertical-esquerda-direita;

/* Valores globais */
modo-escrita: herdar;
modo-escrita: inicial;
modo-escrita: reverter;
modo-escrita: reverter-camada;
modo-escrita: desarmar;

```

# Tradução para CSS

`modo-escrita` é traduzido para [`writing-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/writing-mode).