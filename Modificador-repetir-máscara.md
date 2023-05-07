O modificador FolEs `repetir-máscara` define **como as imagens de máscara são repetidas**. Uma imagem de máscara pode ser repetida ao longo do eixo horizontal, do eixo vertical, de ambos os eixos ou não ser repetida.

# Sintaxe

```foles
/* Valores específicos */
repetir-máscara: repetir-horizontal;
repetir-máscara: repetir-vertical;
repetir-máscara: repetir;
repetir-máscara: espaçar;
repetir-máscara: completar;
repetir-máscara: não-repetir;

/* Sintaxe de dois valores: horizontal | vertical */
repetir-máscara: repetir espaçar;
repetir-máscara: repetir repetir;
repetir-máscara: completar espaçar;
repetir-máscara: não-repetir completar;

/* Valores globais */
repetir-máscara: herdar;
repetir-máscara: inicial;
repetir-máscara: reverter;
repetir-máscara: reverter-camada;
repetir-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `repetir-máscara`
- `repetir-mascara`

# Tradução para CSS

`repetir-máscara` é traduzido para [`mask-repeat`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-repeat).