O modificador FolEs `cor-cursor` define a cor do **cursor de inserção** - o marcador visível onde o próximo caractere digitado será inserido. O mesmo também pode ser chamado de **cursor de entrada de texto**. 

O cursor aparece em elementos como um [campo de texto](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) ou naqueles com o atributo de [conteúdo editável](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes#contenteditable). 

O cursor é normalmente uma linha vertical fina que pisca para ajudar a torná-la mais perceptível. Por padrão, o cursor é preto, o que pode ser alterado com o uso dessa propriedade.

# Sintaxe

```foles
/* cor */
cor-cursor: #f92525;
cor-cursor: rgb(30, 222, 121);
cor-cursor: azul;

/* Valores específicos */
cor-cursor: inverter;

/* Valores globais */
cor-cursor: herdar;
cor-cursor: inicial;
cor-cursor: reverter;
cor-cursor: reverter-camada;
cor-cursor: desarmar;

```

# Tradução para CSS

`cor-cursor` é traduzido para [`caret-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/caret-color).