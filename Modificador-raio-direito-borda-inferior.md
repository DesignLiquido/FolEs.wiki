O modificador FolEs `raio-direito-borda-inferior` **arredonda o canto inferior direito de um elemento**, especificando o raio da elipse e definindo a curvatura do canto.

# Sintaxe

```foles
/* Quando o canto é um círculo */
/* raio-direito-borda-inferior: raio */
raio-direito-borda-inferior: 3px;

/* Valores percentuais */
raio-direito-borda-inferior: 20%; 
raio-direito-borda-inferior: 20% 20%; 
raio-direito-borda-inferior: 20% 10%; 

/* Quando o canto é uma elipse */
/* raio-direito-borda-inferior: horizontal vertical */
raio-direito-borda-inferior: 0.5em 1em;

/* Valores globais */
raio-direito-borda-inferior: herdar;
raio-direito-borda-inferior: inicial;
raio-direito-borda-inferior: reverter;
raio-direito-borda-inferior: reverter-camada;
raio-direito-borda-inferior: desarmar;

```

# Tradução para CSS

`raio-direito-borda-inferior` é traduzido para [`border-bottom-right-radius`](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-right-radius).