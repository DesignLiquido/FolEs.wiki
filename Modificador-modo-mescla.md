O modificador FolEs `modo-mescla` define como o conteúdo de um elemento deve ser mesclado com o conteúdo do elemento pai e o plano de fundo.

# Sintaxe

```foles
/* Valores específicos */
mesclar-fundo: normal;
mesclar-fundo: multiplicar;
mesclar-fundo: sobrepor;
mesclar-fundo: tela;
mesclar-fundo: escurecer;
mesclar-fundo: clarear;
mesclar-fundo: subexposição;
mesclar-fundo: cores-quentes;
mesclar-fundo: luz-forte;
mesclar-fundo: luz-fraca;
mesclar-fundo: diferença;
mesclar-fundo: excluir;
mesclar-fundo: espaçar;
mesclar-fundo: matiz;
mesclar-fundo: saturar;
mesclar-fundo: colorir;
mesclar-fundo: luminosidade;

/* Valores globais */
modo-mescla: herdar;
modo-mescla: inicial;
modo-mescla: reverter;
modo-mescla: reverter-camada;
modo-mescla: desarmar;

```

# Tradução para CSS

`modo-mescla` é traduzido para [`mix-blend-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode).