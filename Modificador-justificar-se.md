O modificador FolEs `justificar-se` define o padrão da propriedade `justificar-se` para todos os itens de um bloco, dando a todos uma forma padrão de justificá-los ao longo do eixo especificado.

# Sintaxe

```foles
/* Valores específicos */
justificar-se: auto;
justificar-se: normal;
justificar-se: esticar;

/* Valores de posição */
justificar-se: centro; 
justificar-se: inicio; 
justificar-se: fim; 
justificar-se: flex-início; /* Alinha itens flexíveis no início */
justificar-se: flex-fim; /* Alinha itens flexíveis no fim */
justificar-se: auto-início; 
justificar-se: auto-fim; 
justificar-se: esquerda; 
justificar-se: direita; 

/* Alinhamento de base */
justificar-se: linha-de-base; 

/* Alinhamento com conteúdo vazado */
justificar-se: seguro centro;
justificar-se: inseguro centro;

/* Valores globais */
justificar-se: herdar;
justificar-se: inicial;
justificar-se: reverter;
justificar-se: reverter-camada;
justificar-se: desarmar;

```

# Tradução para CSS

`justificar-se` é traduzido para [`justify-self`](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-self).