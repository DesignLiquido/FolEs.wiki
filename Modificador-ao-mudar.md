O modificador FolEs `ao-mudar` especifica aos navegadores **como um elemento deve mudar**. Os navegadores podem configurar otimizações antes que um elemento seja realmente alterado. Esses tipos de otimizações podem aumentar a capacidade de resposta de uma página.

# Sintaxe

```foles
/* Valores específicos */
ao-mudar: auto;
ao-mudar: posição-rolagem;
ao-mudar: mudar-conteúdo;

/* Valores globais */
ao-mudar: herdar;
ao-mudar: inicial;
ao-mudar: reverter;
ao-mudar: reverter-camada;
ao-mudar: desarmar;

```

# Tradução para CSS

`ao-mudar` é traduzido para [`will-change`](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change).