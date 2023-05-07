O modificador FolEs `redimensionar` define **se um elemento é redimensionável** e, no caso dos elementos que são, em **quais direções**.

# Sintaxe

```foles
/* Valores específicos */
redimensionar: nenhum;
redimensionar: ambos;
redimensionar: horizontal;
redimensionar: vertical;
redimensionar: em-bloco;
redimensionar: em-linha;

/* Valores globais */
redimensionar: herdar;
redimensionar: inicial;
redimensionar: reverter;
redimensionar: reverter-camada;
redimensionar: desarmar;

```

# Tradução para CSS

`redimensionar` é traduzido para [`resize`](https://developer.mozilla.org/en-US/docs/Web/CSS/resize).