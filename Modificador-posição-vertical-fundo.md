O modificador FolEs `posição-vertical-fundo` define a **posição vertical inicial de cada imagem de plano de fundo**. A posição é relativa à camada de posição definida pela propriedade [`origem-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-origem-fundo).


# Sintaxe

```foles
/* Valores específicos */
posição-vertical-fundo: superior;
posição-vertical-fundo: inferior;
posição-vertical-fundo: esquerda;
posição-vertical-fundo: direita;
posição-vertical-fundo: centro;

/* Valores percentuais */
posição-vertical-fundo: 25% 75%;

/* Valores de comprimento */
posição-vertical-fundo: 0 0;
posição-vertical-fundo: 1cm 2cm;
posição-vertical-fundo: 10ch 8em;

/* Valores laterais relativos */
posição-vertical-fundo: inferior 3px;
posição-vertical-fundo: inferior 10%;

/* Múltiplos valores */
posição-vertical-fundo: 0px, centro;

/* Valores globais */
posição-vertical-fundo: herdar;
posição-vertical-fundo: inicial;
posição-vertical-fundo: reverter;
posição-vertical-fundo: reverter-camada;
posição-vertical-fundo: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `posição-vertical-fundo`
- `posicao-vertical-fundo`

# Tradução para CSS

`posição-vertical-fundo` é traduzido para [`background-position-y`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position-y).