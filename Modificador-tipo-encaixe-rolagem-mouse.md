O modificador FolEs `tipo-encaixe-rolagem-mouse` define **como os pontos de ajuste são aplicados no contêiner de rolagem da página**, caso haja um.

# Sintaxe

```foles
/* Valores específicos */
tipo-encaixe-rolagem-mouse: nenhum;
tipo-encaixe-rolagem-mouse: nenhum;
tipo-encaixe-rolagem-mouse: nenhum;
tipo-encaixe-rolagem-mouse: nenhum;
tipo-encaixe-rolagem-mouse: nenhum;
tipo-encaixe-rolagem-mouse: nenhum;

        "nenhum": "none",
        "horizontal": "x",
        "vertical": "y",
        "em-bloco": "block",
        "em-linha": "inline",
        "ambos": "both",
        "obrigatorio": "mandatory",
        "obrigatório": "mandatory",
        "proximidade": "proximity",

/* Valores globais */
tipo-encaixe-rolagem-mouse: herdar;
tipo-encaixe-rolagem-mouse: inicial;
tipo-encaixe-rolagem-mouse: reverter;
tipo-encaixe-rolagem-mouse: reverter-camada;
tipo-encaixe-rolagem-mouse: desarmar;

```

# Tradução para CSS

`tipo-encaixe-rolagem-mouse` é traduzido para [`scroll-snap-type`](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type).