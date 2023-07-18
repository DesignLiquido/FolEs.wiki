O modificador FolEs `modelo-colunas-em-grade` define os nomes das linhas e as funções de dimensionamento das [colunas da grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid_Column) . 


# Sintaxe

```foles
/* Valores específicos */
modelo-colunas-em-grade: auto;
modelo-colunas-em-grade: nenhum;

/* Valores da faixa de lista */
modelo-colunas-em-grade: 100px 1fr;
modelo-colunas-em-grade: sub-grade;
modelo-colunas-em-grade: alvenaria;
modelo-colunas-em-grade: conteudo-máximo;
modelo-colunas-em-grade: conteudo-mínimo;

/* Valores globais */
modelo-colunas-em-grade: herdar;
modelo-colunas-em-grade: inicial;
modelo-colunas-em-grade: reverter;
modelo-colunas-em-grade: reverter-camada;
modelo-colunas-em-grade: desarmar;

```

# Tradução para CSS

`modelo-colunas-em-grade` é traduzido para [`grid-template-columns`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns).