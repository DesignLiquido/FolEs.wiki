O modificador FolEs `alinhar-itens` define o valor da propriedade `alinhar-se` em todos os elementos filhos. No [flexbox](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_Flexible_Box_Layout), o modificador controla o alinhamento dos itens no [Eixo Cruzado](https://developer.mozilla.org/en-US/docs/Glossary/Cross_Axis). No Layout de [grade](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_Grid_Layout), controla o alinhamento dos itens no Eixo do Bloco, dentro de sua própria área.

# Sintaxe

```foles
/* Valores básicos */
alinhar-itens: normal
alinhar-itens: esticar

/* Valores de posição */
/* O modificador não aceita os valores 'esquerda' e 'direita' */
alinhar-itens: centro
alinhar-itens: inicio
alinhar-itens: início
alinhar-itens: fim
alinhar-itens: flex-inicio
alinhar-itens: flex-início
alinhar-itens: flex-fim
alinhar-itens: auto-inicio
alinhar-itens: auto-início
alinhar-itens: auto-fim

/* Valores de linha de base */
alinhar-itens: inicio-linha-base
alinhar-itens: início-linha-base
alinhar-itens: fim-linha-base
alinhar-itens: linha-base
alinhar-itens: seguro centro;
alinhar-itens: inseguro centro;

/* Valores globais */
alinhar-itens: herdar;
alinhar-itens: inicial;
alinhar-itens: reverter;
alinhar-itens: reverter-camada;
alinhar-itens: desarmar;

```

# Tradução para CSS

`alinhar-itens` é traduzido para [`align-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items).