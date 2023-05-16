O modificador FolEs `estilo-borda` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que define o **estilo** de linha para **todos os quatro lados da borda** de um elemento.

# Sintaxe

```foles
/* Valores específicos */
estilo-borda: nenhum;
estilo-borda: escondido;
estilo-borda: pontilhado;
estilo-borda: tracejado;
estilo-borda: sólido;
estilo-borda: duplicado;
estilo-borda: entalhado;
estilo-borda: sulcado;
estilo-borda: embutido;
estilo-borda: saltado;

/* superior e inferior | esquerda e direita */
estilo-borda: pontilhado solido;

/* superior | esquerda e direita | inferior */
estilo-borda: escondido duplicado tracejado;

/* superior | direita | inferior | esquerda */
estilo-borda: nenhum sólido pontilhado tracejado;

/* Valores globais */
estilo-borda: herdar;
estilo-borda: inicial;
estilo-borda: reverter;
estilo-borda: reverter-camada;
estilo-borda: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`estilo-borda-superior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-estilo-borda-superior);
* [`estilo-borda-esquerda`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-estilo-borda-esquerda);
* [`estilo-borda-direita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-estilo-borda-direita);
* [`estilo-borda-inferior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-estilo-borda-inferior);

# Tradução para CSS

`estilo-borda` é traduzido para [`border-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style).