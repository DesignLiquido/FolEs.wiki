O modificador FolEs `deslocamento-em-âncora` especifica o ponto dentro da caixa de um elemento em movimento no seu `trajeto-deslocamento`.

# Sintaxe

```foles
/* Valores específicos */
deslocamento-em-âncora: superior;
deslocamento-em-âncora: inferior;
deslocamento-em-âncora: esquerda;
deslocamento-em-âncora: direita;
deslocamento-em-âncora: centro;
deslocamento-em-âncora: auto;

/* Valores percentuais */
deslocamento-em-âncora: 25% 75%;

/* Valores de comprimento */
deslocamento-em-âncora: 0 0;
deslocamento-em-âncora: 1cm 2cm;
deslocamento-em-âncora: 10ch 8em;

/* Valores globais */
deslocamento-em-âncora: herdar;
deslocamento-em-âncora: inicial;
deslocamento-em-âncora: reverter;
deslocamento-em-âncora: reverter-camada;
deslocamento-em-âncora: desarmar;
```

# Tradução para CSS

`deslocamento-em-âncora` é traduzido para [`offset-anchor`](https://developer.mozilla.org/en-US/docs/Web/CSS/offset-anchor).