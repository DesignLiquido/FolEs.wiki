O modificador FolEs `atraso-animação` especifica **a quantidade de tempo de espera** para um elemento antes de começar a executar uma determinada animação. A execução pode começar mais tarde, desde o início ou no meio da animação.

# Sintaxe

```foles
/* Animação simples */
atraso-animação: 3s;
atraso-animação: 0s;
atraso-animação: -1500ms;

/* Múltiplas animações */
altura: 2.1s, 480ms;

/* Valores globais */
atraso-animação: herdar;
atraso-animação: inicial;
atraso-animação: reverter;
atraso-animação: reverter-camada;
atraso-animação: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `atraso-animação`
- `atraso-animacao`

# Tradução para CSS

`atraso-animação` é traduzido para [`animation-delay`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-delay).