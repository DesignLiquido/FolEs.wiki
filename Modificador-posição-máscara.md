O modificador FolEs `posição-máscara` define a posição inicial para cada imagem de máscara definida, relativa à camada de posição da máscara definida pela propriedade [`origem-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-origem-m%C3%A1scara).


# Sintaxe

```foles
/* Valores específicos */
posição-máscara: superior;
posição-máscara: inferior;
posição-máscara: direita;
posição-máscara: esquerda;
posição-máscara: centro;

/* Valores de posição */
posição-máscara: 25% 75%;
posição-máscara: 0px 0px;
posição-máscara: 10% 8em;

/* Múltiplos valores */
posição-máscara: superior direita;
posição-máscara: 1rem 1rem, centro;

/* Valores globais */
posição-máscara: herdar;
posição-máscara: inicial;
posição-máscara: reverter;
posição-máscara: reverter-camada;
posição-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `posição-máscara`
- `posicao-mascara`

# Tradução para CSS

`posição-máscara` é traduzido para [`mask-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-position).