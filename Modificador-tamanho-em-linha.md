O modificador FolEs `tamanho-em-linha` define **o tamanho horizontal ou vertical do bloco de um elemento**, dependendo do seu modo de escrita. Corresponde tanto à propriedade [`largura`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura) quanto [`altura`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-altura), dependendo do valor definido na propriedade [`modo-escrita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modo-escrita).

Se o modo de escrita for orientado verticalmente, o valor de `tamanho-em-linha` refere-se à largura do elemento; caso contrário, refere-se à altura do elemento. Uma propriedade relacionada é a [`tamanho-em-bloco`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-em-bloco), que define a outra dimensão do elemento.


# Sintaxe

```foles
/* Valores específicos */
tamanho-em-linha: auto;
tamanho-em-linha: conteúdo-máximo;
tamanho-em-linha: conteúdo-mínimo;

/* Valores de comprimento */
tamanho-em-linha: 300px;
tamanho-em-linha: 25em;

/* Valores percentuais */
tamanho-em-linha: 75%;

/* Valores globais */
tamanho-em-linha: herdar;
tamanho-em-linha: inicial;
tamanho-em-linha: reverter;
tamanho-em-linha: reverter-camada;
tamanho-em-linha: desarmar;

```

# Tradução para CSS

`tamanho-em-linha` é traduzido para [`inline-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/inline-size).