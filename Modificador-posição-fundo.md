O modificador FolEs `posição-fundo` define a **posição inicial de cada imagem de plano de fundo**. A posição é relativa à camada de posição definida pela propriedade [`origem-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-origem-fundo).


# Sintaxe

```foles
/* Valores específicos */
posição-fundo: superior;
posição-fundo: inferior;
posição-fundo: esquerda;
posição-fundo: direita;
posição-fundo: centro;

/* Valores percentuais */
posição-fundo: 25% 75%;

/* Valores de comprimento */
posição-fundo: 0 0;
posição-fundo: 1cm 2cm;
posição-fundo: 10ch 8em;

/* Valores globais */
posição-fundo: herdar;
posição-fundo: inicial;
posição-fundo: reverter;
posição-fundo: reverter-camada;
posição-fundo: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `posição-fundo`
- `posicao-fundo`

# Tradução para CSS

`posição-fundo` é traduzido para [`background-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position).