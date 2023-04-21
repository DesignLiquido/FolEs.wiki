O modificador FolEs `exibição` define se um elemento é tratado como sendo [em bloco ou em linha](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flow_Layout) e define também o layout usado para seus elementos filhos, como o [layout de fluxo](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flow_Layout), [grade](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) ou [flex](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout).

Formalmente, esse modificador define os tipos de exibição interna e externa de um elemento. O tipo externo define a participação de um elemento no layout de fluxo; o tipo interno define o layout dos elementos filhos. Alguns valores são totalmente definidos em suas próprias especificações individuais; por exemplo, o que acontece quando atribuído o valor `flex` é definido na especificação [CSS Flexible Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout).

# Sintaxe

```foles
/* Valores específicos */
exibição: em-bloco;
exibição: em-linha;
exibição: fluxo-comum;
exibição: fluxo-raiz;
exibição: tabela;
exibição: flex;
exibição: em-grade;
exibição: rubí;
exibição: item-lista;
exibição: conteúdo-caixa;
exibição: nenhuma;
exibição: bloco-em-linha;
exibição: tabela-em-linha;
exibição: flex-em-linha;
exibição: grade-em-linha;
exibição: grupo-linhas-tabela;
exibição: grupo-cabeçalho-tabela;
exibição: grupo-rodapé-tabela;
exibição: linha-tabela;
exibição: célula-tabela;
exibição: grupo-colunas-tabela;
exibição: coluna-tabela;
exibição: legenda-tabela;
exibição: base-rubí;
exibição: texto-rubí;
exibição: base-container-rubí;
exibição: texto-container-rubí;

/* Valores globais */
exibição: herdar;
exibição: inicial;
exibição: reverter;
exibição: reverter-camada;
exibição: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `exibição`
- `exibicao`

# Tradução para CSS

`exibição` é traduzido para [`display`](https://developer.mozilla.org/en-US/docs/Web/CSS/display).