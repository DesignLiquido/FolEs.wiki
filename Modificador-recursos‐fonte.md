O modificador FolEs `recursos-fonte` controla recursos tipográficos avançados em fontes do tipo OpenType.


# Sintaxe

```foles
/* Valores específicos */
recursos-fonte: normal;

/* Valores OnlyType */
recursos-fonte: "smcp";

/* Valores globais */
recursos-fonte: herdar;
recursos-fonte: inicial;
recursos-fonte: reverter;
recursos-fonte: reverter-camada;
recursos-fonte: desarmar;

```

# Tradução para CSS

`recursos-fonte` é traduzido para [`font-feature-settings`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-feature-settings).