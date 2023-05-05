O modificador FolEs `raio-esquerdo-borda-inferior` **arredonda o canto inferior esquerdo de um elemento**, especificando o raio da elipse e definindo a curvatura do canto.


# Sintaxe

```foles
/* Quando o canto é um círculo */
/* raio-esquerdo-borda-inferior: raio */
raio-esquerdo-borda-inferior: 3px;

/* Valores percentuais */
raio-esquerdo-borda-inferior: 20%; 
raio-esquerdo-borda-inferior: 20% 20%; 
raio-esquerdo-borda-inferior: 20% 10%; 

/* Quando o canto é uma elipse */
/* raio-esquerdo-borda-inferior: horizontal vertical */
raio-esquerdo-borda-inferior: 0.5em 1em;

/* Valores globais */
raio-esquerdo-borda-inferior: herdar;
raio-esquerdo-borda-inferior: inicial;
raio-esquerdo-borda-inferior: reverter;
raio-esquerdo-borda-inferior: reverter-camada;
raio-esquerdo-borda-inferior: desarmar;

```

# Tradução para CSS

`raio-esquerdo-borda-inferior` é traduzido para [`border-bottom-left-radius`](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-left-radius).