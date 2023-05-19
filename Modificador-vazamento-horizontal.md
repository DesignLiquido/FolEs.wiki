O modificador FolEs `vazamento-horizontal` define **o que é exibido** quando o conteúdo **ultrapassa** as bordas superior e inferior de um elemento de nível de bloco. Isso pode ser **nada**, uma **barra de rolagem** ou **o conteúdo excedente**. Essa propriedade também pode ser definida usando a propriedade abreviada [`vazamento`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-vazamento).

# Sintaxe

```foles
/* Valores específicos */
vazamento-horizontal: visível;
vazamento-horizontal: escondido;
vazamento-horizontal: recortar;
vazamento-horizontal: barra-rolagem;
vazamento-horizontal: auto;

/* Valores globais */
vazamento-horizontal: herdar;
vazamento-horizontal: inicial;
vazamento-horizontal: reverter;
vazamento-horizontal: reverter-camada;
vazamento-horizontal: desarmar;

```

# Tradução para CSS

`vazamento-horizontal` é traduzido para [`overflow-x`](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-x).