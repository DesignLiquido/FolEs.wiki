O modificador FolEs `tamanho-mínimo-em-linha` define **o tamanho mínimo**, horizontal ou vertical, **do bloco de um elemento**, dependendo do seu modo de escrita. Ou seja, corresponde à propriedade [`altura-mínima`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-altura-m%C3%ADnima) ou [`largura-mínima`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura-m%C3%ADnima), dependendo do valor atribuído à [`modo-escrita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modo-escrita).

Uma propriedade relacionada é [`tamanho-mínimo-em-bloco`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-m%C3%ADnimo-em-bloco), que define a outra dimensão do elemento.

# Sintaxe

```foles
/* Valores de comprimento */
tamanho-mínimo-em-linha: 100px;
tamanho-mínimo-em-linha: 5em;

/* Valores percentuais */
tamanho-mínimo-em-linha: 10%;

/* Valores específicos */
tamanho-mínimo-em-linha: conteúdo-máximo;
tamanho-mínimo-em-linha: conteúdo-mínimo;
tamanho-mínimo-em-linha: nenhum;

/* Valores globais */
tamanho-mínimo-em-linha: herdar;
tamanho-mínimo-em-linha: inicial;
tamanho-mínimo-em-linha: reverter;
tamanho-mínimo-em-linha: reverter-camada;
tamanho-mínimo-em-linha: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `tamanho-mínimo-em-linha`
- `tamanho-minimo-em-linha`

# Tradução para CSS

`tamanho-mínimo-em-linha` é traduzido para [`min-inline-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-inline-size).