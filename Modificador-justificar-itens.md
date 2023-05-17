O modificador FolEs `justificar-itens` define o padrão da propriedade [`justificar-se`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-justificar-se) para todos os itens de um bloco, dando a todos uma forma padrão de justificá-los ao longo do eixo especificado.


# Sintaxe

```foles
/* Valores específicos */
justificar-itens: normal;
justificar-itens: esticar;

/* Valores de posição */
justificar-itens: centro; 
justificar-itens: inicio; 
justificar-itens: fim; 
justificar-itens: flex-início; /* Alinha itens flexíveis no início */
justificar-itens: flex-fim; /* Alinha itens flexíveis no fim */
justificar-itens: auto-início; 
justificar-itens: auto-fim; 
justificar-itens: esquerda; 
justificar-itens: direita; 

/* Alinhamento de base */
justificar-itens: linha-de-base; 

/* Alinhamento com conteúdo vazado */
justificar-itens: seguro centro;
justificar-itens: inseguro centro;

/* Alinhamento do tipo legado */
justificar-itens: legado direito;
justificar-itens: legado esquerdo;
justificar-itens: legado centro;

/* Valores globais */
justificar-itens: herdar;
justificar-itens: inicial;
justificar-itens: reverter;
justificar-itens: reverter-camada;
justificar-itens: desarmar;

```

# Tradução para CSS

`justificar-itens` é traduzido para [`justify-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-items).