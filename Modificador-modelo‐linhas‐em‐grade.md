O modificador FolEs `modelo-linhas-em-grade` define os nomes das linhas e as funções de dimensionamento das [linhas da grade](https://developer.mozilla.org/en-US/docs/Glossary/Grid_Row).


# Sintaxe

```foles
/* Valores específicos */
modelo-linhas-em-grade: auto;
modelo-linhas-em-grade: nenhum;

/* Valores da faixa de lista */
modelo-linhas-em-grade: 100px 1fr;
modelo-linhas-em-grade: sub-grade;
modelo-linhas-em-grade: alvenaria;
modelo-linhas-em-grade: conteudo-máximo;
modelo-linhas-em-grade: conteudo-mínimo;

/* Valores globais */
modelo-linhas-em-grade: herdar;
modelo-linhas-em-grade: inicial;
modelo-linhas-em-grade: reverter;
modelo-linhas-em-grade: reverter-camada;
modelo-linhas-em-grade: desarmar;

```

# Tradução para CSS

`modelo-linhas-em-grade` é traduzido para [`grid-template-rows`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-rows).