O modificador FolEs `incrementar-contador` aumenta ou diminui o valor de um [contador](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Counter_Styles/Using_CSS_counters) em um determinado valor.

# Sintaxe

```foles
/* Valores específicos */
incrementar-contador: nenhum;

/* Decrementa o contador chamado "meu-contador" em 1 /*
incrementar-contador: meu-contador -1;

/* Incrementa o "contador-especial" em 1 e decrementa o "contador-normal" em 4 */
incrementar-contador: contador-especial contador-normal -4;

/* Valores globais */
incrementar-contador: herdar;
incrementar-contador: inicial;
incrementar-contador: reverter;
incrementar-contador: reverter-camada;
incrementar-contador: desarmar;

```

# Tradução para CSS

`incrementar-contador` é traduzido para [`counter-increment`](https://developer.mozilla.org/en-US/docs/Web/CSS/counter-increment).