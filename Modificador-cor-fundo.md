O modificador FolEs `cor-fundo` define a cor de fundo de um elemento.

# Sintaxe

```foles
/* Valores específicos */
cor-fundo: vermelho;
cor-fundo: indigo;

/* Valor Hexadecimal */
cor-fundo: #bbff00; /* opaco */
cor-fundo: #11ffee00; /* transparente */
cor-fundo: #11ffeeff; /* totalmente opaco */

/* Valor RGB */
cor-fundo: rgb(255 255 128); 
cor-fundo: rgb(117 190 218 / 0.5);

/* Valor HSL */
cor-fundo: hsl(50 33% 25%);
cor-fundo: hsl(50 33% 25% / 0.75); 

/* Valores globais */
cor-fundo: herdar;
cor-fundo: inicial;
cor-fundo: reverter;
cor-fundo: reverter-camada;
cor-fundo: desarmar;
```

# Tradução para CSS

`cor-fundo` é traduzido para [`background-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color).