O modificador FolEs `deslocar-pontuação` especifica **se um sinal de pontuação** deve ficar **no início ou no final de uma linha de texto**. A pontuação deslocada pode ser colocada fora da caixa de linha


# Sintaxe

```foles
/* Valores específicos */
deslocar-pontuação: nenhum;
deslocar-pontuação: primeiro;
deslocar-pontuação: último;
deslocar-pontuação: forçar-fim;
deslocar-pontuação: permitir-fim;

/* Valores globais */
deslocar-pontuação: herdar;
deslocar-pontuação: inicial;
deslocar-pontuação: reverter;
deslocar-pontuação: reverter-camada;
deslocar-pontuação: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `deslocar-pontuação`
- `deslocar-pontuacao`

# Tradução para CSS

`deslocar-pontuação` é traduzido para [`hanging-punctuation`](https://developer.mozilla.org/en-US/docs/Web/CSS/hanging-punctuation).