O modificador FolEs `toque-tela` define como **a região de um elemento pode ser manipulada** por um usuário que utilize uma tela sensível ao toque (por exemplo, ampliando os recursos incorporados ao navegador).

# Sintaxe

```foles
/* Valores específicos */
toque-tela: auto;
toque-tela: nenhum;
toque-tela: panorama-horizontal;
toque-tela: panorama-vertical;
toque-tela: panorama-esquerdo;
toque-tela: panorama-direito;
toque-tela: panorama-superior;
toque-tela: panorama-inferior;
toque-tela: manipulação;
toque-tela: zoom-pinça;

/* Valores globais */
toque-tela: herdar;
toque-tela: inicial;
toque-tela: reverter;
toque-tela: reverter-camada;
toque-tela: desarmar;

```

# Tradução para CSS

`toque-tela` é traduzido para [`touch-action`](https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action).