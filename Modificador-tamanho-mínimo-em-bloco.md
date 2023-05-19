O modificador FolEs `tamanho-mínimo-em-bloco` define **o tamanho mínimo**, horizontal ou vertical, **do bloco de um elemento**, dependendo do seu modo de escrita. Ou seja, corresponde à propriedade [`altura-mínima`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-altura-m%C3%ADnima) ou [`largura-mínima`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura-m%C3%ADnima), dependendo do valor atribuído à [`modo-escrita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modo-escrita).

Se o modo de escrita for orientado **verticalmente**, o valor de `tamanho-mínimo-em-bloco` refere-se à [`largura-mínima`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura-m%C3%ADnima) do elemento; caso contrário, refere-se à [`altura-mínima`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-altura-m%C3%ADnima) do elemento. 

Uma propriedade relacionada é [`tamanho-mínimo-em-linha`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-m%C3%ADnimo-em-linha), que define a outra dimensão do elemento.

# Sintaxe

```foles
/* Valores de comprimento */
tamanho-mínimo-em-bloco: 100px;
tamanho-mínimo-em-bloco: 5em;

/* Valores percentuais */
tamanho-mínimo-em-bloco: 10%;

/* Valores específicos */
tamanho-mínimo-em-bloco: conteúdo-máximo;
tamanho-mínimo-em-bloco: conteúdo-mínimo;
tamanho-mínimo-em-bloco: nenhum;

/* Valores globais */
tamanho-mínimo-em-bloco: herdar;
tamanho-mínimo-em-bloco: inicial;
tamanho-mínimo-em-bloco: reverter;
tamanho-mínimo-em-bloco: reverter-camada;
tamanho-mínimo-em-bloco: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `tamanho-mínimo-em-bloco`
- `tamanho-minimo-em-bloco`

# Tradução para CSS

`tamanho-mínimo-em-bloco` é traduzido para [`min-block-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-block-size).