O modificador FolEs `tipo-máscara` define se um elemento SVG é usado como uma **luminância** ou uma **máscara alfa**. Aplica-se ao próprio elemento `máscara`.

Esta propriedade pode ser substituída por `modo-máscara`, que tem o mesmo efeito, mas se aplica ao elemento onde a máscara é usada. As máscaras **alfa** geralmente são mais rápidas de renderizar.

# Sintaxe

```foles
/* Valores específicos */
tipo-máscara: alfa;
tipo-máscara: luminância;

/* Valores globais */
tipo-máscara: herdar;
tipo-máscara: inicial;
tipo-máscara: reverter;
tipo-máscara: reverter-camada;
tipo-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `tipo-máscara`
- `tipo-mascara`

# Tradução para CSS

`tipo-máscara` é traduzido para [`mask-type`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-type).