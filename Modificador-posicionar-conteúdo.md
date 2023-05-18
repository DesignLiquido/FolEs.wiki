O modificador FolEs `posicionar-conteúdo` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que permite **alinhar o conteúdo ao longo das direções de bloco e linha de uma só vez** (ou seja, as propriedades [`alinhar-conteúdo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-alinhar-conte%C3%BAdo) e [`justificar-conteúdo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-justificar-conte%C3%BAdo)) em um sistema de layout relevante, como [Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) ou [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout) .

# Sintaxe

```foles
/* Valores de posição */
/* A propriedade 'alinhar-conteúdo' não aceita 'direita' e 'esquerda' como valores */
posicionar-conteúdo: centro início;
posicionar-conteúdo: início centro;
posicionar-conteúdo: fim esquerda;
posicionar-conteúdo: flex-início centro;
posicionar-conteúdo: flex-fim centro;

/* Alinhamento a partir da linha de base */
posicionar-conteúdo: linha-de-base centro;
posicionar-conteúdo: primeira linha-de-base espaço-uniforme;
posicionar-conteúdo: última linha-de-base direita;

/* Alinhamento distribuído */
posicionar-conteúdo: espaço-entre espaço-uniforme;
posicionar-conteúdo: espaço-ao-redor espaço-uniforme;
posicionar-conteúdo: espaço-uniforme esticar;
posicionar-conteúdo: esticar espaço-uniforme;

/* Valores globais */
posicionar-conteúdo: herdar;
posicionar-conteúdo: inicial;
posicionar-conteúdo: reverter;
posicionar-conteúdo: reverter-camada;
posicionar-conteúdo: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`alinhar-conteúdo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-alinhar-conte%C3%BAdo);
* [`justificar-conteúdo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-justificar-conte%C3%BAdo).

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `posicionar-conteúdo`
- `posicionar-conteudo`

# Tradução para CSS

`posicionar-conteúdo` é traduzido para [`place-content`](https://developer.mozilla.org/en-US/docs/Web/CSS/place-content).