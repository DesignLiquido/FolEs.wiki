O modificador FolEs `posição` define **como um elemento é posicionado** em um documento. As propriedades [`posição-superior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-superior), [`posição-inferior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-inferior), [`posição-direita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-direita) e [`posição-esquerda`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-esquerda) determinam a localização final dos elementos posicionados.


# Sintaxe

```foles
/* Valores específicos */
posição: dentro;
posição: relativa;
posição: absoluta;
posição: fixa;
posição: colada;

/* Valores globais */
posição: herdar;
posição: inicial;
posição: reverter;
posição: reverter-camada;
posição: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `posição`
- `posicao`

# Tradução para CSS

`posição` é traduzido para [`position`](https://developer.mozilla.org/en-US/docs/Web/CSS/position).