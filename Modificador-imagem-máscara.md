O modificador FolEs `imagem-máscara` define a imagem que é usada como camada de máscara para um elemento. Por padrão, isso significa que o canal alfa da imagem da máscara será multiplicado pelo canal alfa do elemento.


# Sintaxe

```foles
/* Valores específicos */
imagem-máscara: nenhuma;

/* Valores URL */
imagem-máscara: url("/images/border.png");

/* Valores globais */
imagem-máscara: herdar;
imagem-máscara: inicial;
imagem-máscara: reverter;
imagem-máscara: reverter-camada;
imagem-máscara: desarmar;

```

# Tradução para CSS

`imagem-máscara` é traduzido para [`mask-image`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-image).