O modificador FolEs `vazamento-texto` define como o conteúdo oculto que ultrapassa o limite do elemento é sinalizado para os usuários. Ele pode ser **recortado**, exibir **reticências (' ')** ou exibir uma **string personalizada**.

# Sintaxe

```foles
/* Valores específicos */
vazamento-texto: recortar;
vazamento-texto: elipse;

/* Valores globais */
vazamento-texto: herdar;
vazamento-texto: inicial;
vazamento-texto: reverter;
vazamento-texto: reverter-camada;
vazamento-texto: desarmar;

```

# Tradução para CSS

`vazamento-texto` é traduzido para [`text-overflow`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-overflow).