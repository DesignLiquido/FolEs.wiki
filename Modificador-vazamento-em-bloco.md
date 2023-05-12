O modificador FolEs `vazamento-em-bloco` define **o que é exibido** quando o conteúdo **ultrapassa** as bordas inicial e final do bloco de uma caixa. Isso pode ser **nada**, uma **barra de rolagem** ou **o conteúdo excedente**.

# Sintaxe

```foles
/* Valores específicos */
vazamento-em-bloco: visível;
vazamento-em-bloco: escondido;
vazamento-em-bloco: recortar;
vazamento-em-bloco: barra-rolagem;
vazamento-em-bloco: auto;

/* Valores globais */
vazamento-em-bloco: herdar;
vazamento-em-bloco: inicial;
vazamento-em-bloco: reverter;
vazamento-em-bloco: reverter-camada;
vazamento-em-bloco: desarmar;

```

# Tradução para CSS

`vazamento-em-bloco` é traduzido para [`overflow-block`](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-block).