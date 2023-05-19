O modificador FolEs `tamanho-grade` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que especifica **o tamanho e a localização de um item** dentro de uma [grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid), contribuindo com uma **linha**, uma **extensão** ou **nada** (automático) para seu posicionamento, especificando assim as bordas de sua [área de grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid_Areas).

# Sintaxe

```foles
/* Valores específicos */
tamanho-grade: auto;
tamanho-grade: auto / auto;
tamanho-grade: auto / auto / auto;
tamanho-grade: auto / auto / auto / auto;

/* Valores customizados */
tamanho-grade: area-em-grade;
tamanho-grade: area-em-grade / outra-area-em-grade;

/* Valor inteiro e customizado */
tamanho-grade: 4 area-em-grade;
tamanho-grade: 4 area-em-grade / 2 outra-area-em-grade;

/* Valores globais */
tamanho-grade: herdar;
tamanho-grade: inicial;
tamanho-grade: reverter;
tamanho-grade: reverter-camada;
tamanho-grade: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`início-linha-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-in%C3%ADcio-linha-em-grade);
* [`início-coluna-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-in%C3%ADcio-coluna-em-grade);
* [`fim-linha-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-fim-linha-em-grade);
* [`fim-coluna-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-fim-coluna-em-grade).

# Tradução para CSS

`tamanho-grade` é traduzido para [`grid-area`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-area).