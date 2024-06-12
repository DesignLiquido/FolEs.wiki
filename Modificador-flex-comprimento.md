O modificador FolEs `flex-comprimento` define **o tamanho inicial de um item flexível**. Ele define também o tamanho da caixa de conteúdo, a menos que este seja definido com a propriedade [`tamanho-caixa`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-caixa).

# Sintaxe

```foles
/* Valores de largura específica */
flex-comprimento: 10em;
flex-comprimento: 3px;
flex-comprimento: 50%;
flex-comprimento: auto;

/* Valores específicos */
flex-comprimento: conteúdo-máximo;
flex-comprimento: conteúdo-mínimo;
flex-comprimento: ajustar-conteúdo;

/* Dimensiona o comprimento com base no conteúdo do item */
flex-comprimento: conteúdo;

/* Valores globais */
flex-comprimento: herdar;
flex-comprimento: inicial;
flex-comprimento: reverter;
flex-comprimento: reverter-camada;
flex-comprimento: desarmar;

```

# Tradução para CSS

`flex-comprimento` é traduzido para [`flex-basis`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-basis).