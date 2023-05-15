O modificador FolEs `ajustar-tamanho-fonte` define **o tamanho das letras minúsculas** em relação ao valor especificado na propriedade [`tamanho-fonte`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-fonte) (que define o tamanho das letras maiúsculas).

# Sintaxe

```foles
/* Valores específicos */
ajustar-tamanho-fonte: nenhum;       /* Utiliza o valor especificado em tamanho-fonte */

/* Valores numéricos */
ajustar-tamanho-fonte: 0.5;      /* Letras minúsculas terão metade do valor especificado em tamanho-fonte */

/* Valores globais */
ajustar-tamanho-fonte: herdar;
ajustar-tamanho-fonte: inicial;
ajustar-tamanho-fonte: reverter;
ajustar-tamanho-fonte: reverter-camada;
ajustar-tamanho-fonte: desarmar;

```

# Tradução para CSS

`ajustar-tamanho-fonte` é traduzido para [`font-size-adjust`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size-adjust).