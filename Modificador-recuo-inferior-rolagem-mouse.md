O modificador FolEs `recuo-inferior-rolagem-mouse` define **deslocamentos para a parte inferior** da região de visualização ideal do _scrollport_ (a região de destino para colocar as coisas à vista do usuário). Isso permite que o autor exclua regiões do _scrollport_ que são obscurecidas por outro conteúdo, como barras de ferramentas ou barras laterais de posição fixa, ou coloque mais espaço entre um elemento de destino e as bordas do _scrollport_.

# Sintaxe

```foles
/* Valores específicos */
recuo-inferior-rolagem-mouse: auto;

/* Valores de comprimento */
recuo-inferior-rolagem-mouse: 10px;
recuo-inferior-rolagem-mouse: 1em;
recuo-inferior-rolagem-mouse: 10%;

/* Valores globais */
recuo-inferior-rolagem-mouse: herdar;
recuo-inferior-rolagem-mouse: inicial;
recuo-inferior-rolagem-mouse: reverter;
recuo-inferior-rolagem-mouse: reverter-camada;
recuo-inferior-rolagem-mouse: desarmar;

```

# Tradução para CSS

`recuo-inferior-rolagem-mouse` é traduzido para [`scroll-padding-bottom`](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-padding-bottom).