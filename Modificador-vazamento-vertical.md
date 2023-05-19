O modificador FolEs `vazamento-vertical` define **o que é exibido** quando o conteúdo **ultrapassa** as bordas superior e inferior de um elemento em nível de bloco. Isso pode ser **nada**, uma **barra de rolagem** ou **o conteúdo excedente**. Essa propriedade também pode ser definida usando a propriedade abreviada [`vazamento`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-vazamento).

# Sintaxe

```foles
/* Valores específicos */
vazamento-vertical: visível;
vazamento-vertical: escondido;
vazamento-vertical: recortar;
vazamento-vertical: barra-rolagem;
vazamento-vertical: auto;

/* Valores globais */
vazamento-vertical: herdar;
vazamento-vertical: inicial;
vazamento-vertical: reverter;
vazamento-vertical: reverter-camada;
vazamento-vertical: desarmar;

```

# Tradução para CSS

`vazamento-vertical` é traduzido para [`overflow-y`](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-y).