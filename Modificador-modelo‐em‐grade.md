O modificador FolEs `modelo-em-grade` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) para definir [colunas de grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid_Column) , [linhas de grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid_Row) e [áreas de grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid_Areas).


# Sintaxe

```foles
/* Valores específicos */
modelo-em-grade: auto;
modelo-em-grade: nenhum;

/* Valores da faixa de lista */
modelo-em-grade: 100px 1fr;
modelo-em-grade: sub-grade;
modelo-em-grade: alvenaria;
modelo-em-grade: conteudo-máximo;
modelo-em-grade: conteudo-mínimo;

/* Valores globais */
modelo-em-grade: herdar;
modelo-em-grade: inicial;
modelo-em-grade: reverter;
modelo-em-grade: reverter-camada;
modelo-em-grade: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`modelo-geral-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modelo%E2%80%90geral%E2%80%90em%E2%80%90grade);
* [`modelo-colunas-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modelo%E2%80%90colunas%E2%80%90em%E2%80%90grade);
* [`modelo-linhas-em-grade`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modelo%E2%80%90linhas%E2%80%90em%E2%80%90grade);


# Tradução para CSS

`modelo-em-grade` é traduzido para [`grid-template`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns).