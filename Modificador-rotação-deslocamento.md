O modificador FolEs `rotação-deslocamento` define a **orientação/direção do elemento** conforme ele é posicionado ao longo do `trajeto-deslocamento`.


# Sintaxe

```foles
/* Valores específicos */
rotação-deslocamento: auto;
rotação-deslocamento: inverter;

/* Valores angulares */
rotação-deslocamento: 90deg;
rotação-deslocamento: 0.5turn;

/* Segue a direção do caminho, com ângulo adicional opcional */
rotação-deslocamento: auto 45deg;

/* Valores globais */
rotação-deslocamento: herdar;
rotação-deslocamento: inicial;
rotação-deslocamento: reverter;
rotação-deslocamento: reverter-camada;
rotação-deslocamento: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `rotação-deslocamento`
- `rotacao-deslocamento`

# Tradução para CSS

`rotação-deslocamento` é traduzido para [`offset-rotate`](https://developer.mozilla.org/en-US/docs/Web/CSS/offset-rotate).