O modificador FolEs `texto-bidirecional`, juntamente com a propriedade [`direção`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-dire%C3%A7%C3%A3o), determina **como o texto bidirecional é tratado em um documento**. 

Por exemplo, se um bloco de conteúdo contiver texto da esquerda para a direita e da direita para a esquerda, o agente do usuário usará um algoritmo Unicode para decidir **como exibir o texto**. O modificador substitui esse algoritmo e permite que o desenvolvedor controle a incorporação de texto.

# Sintaxe

```foles
/* Valores específicos */
texto-bidirecional: normal;
texto-bidirecional: embutir;
texto-bidirecional: isolar;
texto-bidirecional: substituir-bidirecional;
texto-bidirecional: substituir-isolar;
texto-bidirecional: texto-simples;

/* Valores globais */
texto-bidirecional: herdar;
texto-bidirecional: inicial;
texto-bidirecional: reverter;
texto-bidirecional: reverter-camada;
texto-bidirecional: desarmar;

```

# Tradução para CSS

`texto-bidirecional` é traduzido para [`unicode-bidi`](https://developer.mozilla.org/en-US/docs/Web/CSS/unicode-bidi).