O modificador FolEs `repetir-imagem-borda` define como as [regiões de borda](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image-slice#edge-regions) e a [região intermediária](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image-slice#middle-region) de uma imagem **são ajustadas para caber nas dimensões** da [imagem de borda](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image) de um elemento.

A região do meio pode ser exibida atribuindo o valor `preencher` à propriedade [`fatiar-imagem-borda`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-fatiar-imagem-borda).


# Sintaxe

```foles
/* Valores específicos */
repetir-imagem-borda: esticar;
repetir-imagem-borda: repetir;
repetir-imagem-borda: completar;
repetir-imagem-borda: espaçar;

/* superior e inferior | direita e esquerda */
repetir-imagem-borda: completar esticar;

/* Valores globais */
repetir-imagem-borda: herdar;
repetir-imagem-borda: inicial;
repetir-imagem-borda: reverter;
repetir-imagem-borda: reverter-camada;
repetir-imagem-borda: desarmar;

```

# Tradução para CSS

`repetir-imagem-borda` é traduzido para [`border-image-repeat`](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image-repeat).