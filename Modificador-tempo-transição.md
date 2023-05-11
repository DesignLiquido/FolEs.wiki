O modificador FolEs `tempo-transição` define como os valores intermediários são calculados para as propriedades CSS afetadas por um [efeito de transição](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions).


# Sintaxe

```foles
/* Valores específicos */
tempo-transição: velocidade-normal;
tempo-transição: início-lento;
tempo-transição: final-lento;
tempo-transição: início-final-lento;
tempo-transição: linear;
tempo-transição: passo-inicial;
tempo-transição: passo-final;

/* Valores globais */
tempo-transição: herdar;
tempo-transição: inicial;
tempo-transição: reverter;
tempo-transição: reverter-camada;
tempo-transição: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `tempo-transição`
- `tempo-transicao`

# Tradução para CSS

`tempo-transição` é traduzido para [`transition-timing-function`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function).