O modificador FolEs `repetir-animação` define **o número de vezes** que uma sequência de animação deve ser reproduzida antes de parar.


# Sintaxe

```foles
/* Valores específicos */
repetir-animação: infinito;

/* Valores numéricos */
repetir-animação: 3;
repetir-animação: 2.4;

/* Múltiplos valores */
repetir-animação: 2, 0, infinito;

/* Valores globais */
repetir-animação: herdar;
repetir-animação: inicial;
repetir-animação: reverter;
repetir-animação: reverter-camada;
repetir-animação: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `repetir-animação`
- `repetir-animacao`

# Tradução para CSS

`repetir-animação` é traduzido para [`animation-iteration-count`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-iteration-count).