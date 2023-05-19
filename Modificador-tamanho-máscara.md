O modificador FolEs `tamanho-máscara` especifica **os tamanhos das imagens de máscara**. O tamanho da imagem pode ser **total** ou **parcialmente limitado** para preservar sua proporção.

# Sintaxe

```foles
/* Valores específicos */
tamanho-máscara: conter;
tamanho-máscara: cobrir;

/* Sintaxe de UM valor */
/* define a largura da imagem (a altura é definida como 'auto') */
tamanho-máscara: 50%;
tamanho-máscara: 3em;
tamanho-máscara: 12px;
tamanho-máscara: auto;

/* Sintaxe de DOIS valores */
/* relativos à largura e à altura, respectivamente */
tamanho-máscara: 50% auto;
tamanho-máscara: 3em 25%;
tamanho-máscara: auto 6px;
tamanho-máscara: auto auto;

/* Múltiplos valores */
/* Importante notar que o valor abaixo, com vírgula, é diferente de tamanho-máscara: auto auto */
tamanho-máscara: auto, auto;
tamanho-máscara: 50%, 25%, 25%;
tamanho-máscara: 6px, auto, conter;

/* Valores globais */
tamanho-máscara: herdar;
tamanho-máscara: inicial;
tamanho-máscara: reverter;
tamanho-máscara: reverter-camada;
tamanho-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `tamanho-máscara`
- `tamanho-mascara`

# Tradução para CSS

`tamanho-máscara` é traduzido para [`mask-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-size).