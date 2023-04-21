O modificador FolEs `modo-máscara`  define se a referência de máscara definida pela propriedade `imagem-máscara` é tratada como **luminância** ou máscara **alfa**.


# Sintaxe

```foles
/* Valores específicos */
modo-máscara: alfa;
modo-máscara: luminância;
modo-máscara: fonte-correspondente;

/* Valores globais */
modo-máscara: herdar;
modo-máscara: inicial;
modo-máscara: reverter;
modo-máscara: reverter-camada;
modo-máscara: desarmar;
```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `modo-máscara`
- `modo-mascara`

# Tradução para CSS

`modo-máscara` é traduzido para [`mask-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-mode).