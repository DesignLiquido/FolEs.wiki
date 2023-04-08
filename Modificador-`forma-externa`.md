O modificador FolEs `forma-externa` define uma forma - que pode ou não ser retangular - em torno da qual o conteúdo do tipo alinhado deve ser agrupado.

# Sintaxe

```foles
/* Valores específicos */
forma-externa: auto;
forma-externa: auto;
forma-externa: auto;
forma-externa: auto;

        "nenhuma": "none",
        "margem-caixa": "margin-box",
        "conteudo-caixa": "content-box",
        "conteúdo-caixa": "content-box",
        "borda-caixa": "border-box",
        "preenchimento-caixa": "padding-box",

/* Valores globais */
forma-externa: herdar;
forma-externa: inicial;
forma-externa: reverter;
forma-externa: reverter-camada;
forma-externa: desarmar;

```

# Tradução para CSS

`forma-externa` é traduzido para [`shape-outside`](https://developer.mozilla.org/en-US/docs/Web/CSS/shape-outside).