O modificador FolEs `fundo` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que define todas as propriedades de estilo de plano de fundo de uma só vez, como cor, imagem, origem e tamanho ou método de repetição. As propriedades de fundo não definidas através desse modificador são definidas com seus valores padrão.

# Sintaxe

```foles
/* cor-fundo */
fundo: verde;

/* imagem-fundo e repetir-fundo */
fundo: url("test.jpg") repetir-vertical;

/* recortar-fundo e cor-fundo */
fundo: borda #f5f5a6;

/* Definindo uma imagem com escala e centralizada */
fundo: não-repetir centro/80% url("../img/image.png");

/* Valores globais */
fundo: herdar;
fundo: inicial;
fundo: reverter;
fundo: reverter-camada;
fundo: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`fixar-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-fixar-fundo);
* [`recortar-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-recortar-fundo);
* [`cor-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-cor-fundo);
* [`imagem-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-imagem-fundo);
* [`origem-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-origem-fundo);
* [`posição-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posição-fundo);
* [`repetir-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-repetir-fundo);
* [`tamanho-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-fundo);

# Tradução para CSS

`fundo` é traduzido para [`background`](https://developer.mozilla.org/en-US/docs/Web/CSS/background).