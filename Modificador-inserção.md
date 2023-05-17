O modificador FolEs `inserção` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que corresponde às propriedades [`posição-superior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-superior), [`posição-direita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-direita), [`posição-inferior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-inferior) e [`posição-esquerda`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-esquerda).


# Sintaxe

```foles
/* Valores de comprimento */
/* valor referente a todos os lados */
inserção: 10px; 

/* superior e inferior | direita e esquerda */
inserção: 4px 8px;

/* superior | direita e esquerda | inferior */
inserção: 5px 15px 10px;

/* superior | direita | inferior | esquerda */
inserção: 2.4em 3em 3em 3em;

/* Valores percentuais */
inserção: 10% 5% 5% 5%;

/* Valores específicos */
inserção: auto;

/* Valores globais */
inserção: herdar;
inserção: inicial;
inserção: reverter;
inserção: reverter-camada;
inserção: desarmar;

```
# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`posição-superior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-superior);
* [`posição-direita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-direita);
* [`posição-inferior`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-inferior);
* [`posição-esquerda`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-esquerda## ).

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `inserção`
- `insercao`

# Tradução para CSS

`inserção` é traduzido para [`inset`](https://developer.mozilla.org/en-US/docs/Web/CSS/inset).