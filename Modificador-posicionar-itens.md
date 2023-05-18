O modificador FolEs `posicionar-itens` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que permite **alinhar os itens ao longo das direções de bloco e linha de uma só vez** (ou seja, as propriedades [`alinhar-itens`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-alinhar-itens) e [`justificar-itens`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-justificar-itens)) em um sistema de layout relevante, como [Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) ou [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout) .

# Sintaxe

```foles
/* Valores específicos */
posicionar-itens: centro;
posicionar-itens: normal início;

/* Alinhamento posicional */
posicionar-itens: centro normal;
posicionar-itens: início legado;
posicionar-itens: fim normal;
posicionar-itens: auto-início legado;
posicionar-itens: auto-fim normal;
posicionar-itens: flex-início legado;
posicionar-itens: flex-fim normal;

/* Alinhamento de linha de base */
posicionar-itens: linha-de-base normal;
posicionar-itens: primeira linha-de-base legado;
posicionar-itens: última linha-de-base normal;
posicionar-itens: esticar legado;

/* Valores globais */
posicionar-itens: herdar;
posicionar-itens: inicial;
posicionar-itens: reverter;
posicionar-itens: reverter-camada;
posicionar-itens: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`alinhar-itens`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-alinhar-itens);
* [`justificar-itens`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-justificar-itens).

# Tradução para CSS

`posicionar-itens` é traduzido para [`place-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/place-items).