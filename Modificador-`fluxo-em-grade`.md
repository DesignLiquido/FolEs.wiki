O modificador FolEs `fluxo-em-grade` controla como o algoritmo de posicionamento automático funciona, especificando exatamente como os itens posicionados automaticamente fluem na grade.

# Sintaxe

```foles
/* Valores específicos */
fluxo-em-grade: linha;
fluxo-em-grade: coluna;
fluxo-em-grade: denso;

/* Valores globais */
fluxo-em-grade: herdar;
fluxo-em-grade: inicial;
fluxo-em-grade: reverter;
fluxo-em-grade: reverter-camada;
fluxo-em-grade: desarmar;

```

# Tradução para CSS

`fluxo-em-grade` é traduzido para [`grid-auto-flow`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-flow).