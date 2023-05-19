O modificador FolEs `sombra-texto` **adiciona sombras ao texto**. Ele aceita uma lista de sombras separadas por vírgulas a serem aplicadas ao texto, independente do valor atribuído à propriedade [`decoração-texto`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-decora%C3%A7%C3%A3o-texto). Cada sombra é descrita por alguma combinação de deslocamentos X (horizontal) e Y (vertical) do elemento, raio de desfoque e cor.

# Sintaxe

```foles
/* horizontal | vertical | raio de desfoque | cor */
sombra-texto: 1px 1px 2px preto;

/* cor | horizontal | vertical | raio de desfoque */
sombra-texto: #fc0 1px 0 10px;

/* horizontal | vertical | cor */
sombra-texto: 5px 5px #558abb;

/* cor | horizontal | vertical */
sombra-texto: branco 2px 5px;

/* Valores globais */
sombra-texto: herdar;
sombra-texto: inicial;
sombra-texto: reverter;
sombra-texto: reverter-camada;
sombra-texto: desarmar;

```

# Tradução para CSS

`sombra-texto` é traduzido para [`text-shadow`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-shadow).