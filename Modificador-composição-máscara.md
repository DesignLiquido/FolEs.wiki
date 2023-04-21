O modificador FolEs `composição-máscara` representa uma operação de composição usada na camada de máscara atual com as camadas de máscara abaixo dela.

# Sintaxe

```foles
/* Valores específicos */
composição-máscara: adicionar;
composição-máscara: subtrair;
composição-máscara: cruzar;
composição-máscara: excluir;

/* Valores globais */
composição-máscara: herdar;
composição-máscara: inicial;
composição-máscara: reverter;
composição-máscara: reverter-camada;
composição-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `composição-máscara`;
- `composicao-mascara`;

# Tradução para CSS

`composição-máscara` é traduzido para [`mask-composite`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-composite).