O modificador FolEs `tamanho-fonte` define **o tamanho da fonte do texto** de uma aplicação. Alterar o tamanho da fonte também atualiza os tamanhos das unidades relativas ao tamanho da fonte, como os quantificadores de comprimento `em`, `ex` e assim por diante.

# Sintaxe

```foles
/* Valores de tamanho absoluto */
tamanho-fonte: extra-pequeno;
tamanho-fonte: muito-pequeno;
tamanho-fonte: pequeno;
tamanho-fonte: médio;
tamanho-fonte: grande;
tamanho-fonte: muito-grande;
tamanho-fonte: extra-grande;
tamanho-fonte: gigante;

/* Valores de tamanho relativo */
tamanho-fonte: maior;
tamanho-fonte: menor;

/* Valores de comprimento */
tamanho-fonte: 12px;
tamanho-fonte: 0.8em;

/* Valores percentuais */
tamanho-fonte: 80%;

/* Valores globais */
tamanho-fonte: herdar;
tamanho-fonte: inicial;
tamanho-fonte: reverter;
tamanho-fonte: reverter-camada;
tamanho-fonte: desarmar;

```

# Tradução para CSS

`tamanho-fonte` é traduzido para [`font-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size).