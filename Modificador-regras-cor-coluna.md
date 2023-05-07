O modificador FolEs `regras-cor-coluna` define **a cor da linha** desenhada entre as colunas em um layout de várias colunas.


# Sintaxe

```foles
/* Valores específicos */
regras-cor-coluna: vermelho;
regras-cor-coluna: rgb(192 56 78);
regras-cor-coluna: transparente;
regras-cor-coluna: hsl(0 100% 50% / 0.6);

/* Valores globais */
regras-cor-coluna: herdar;
regras-cor-coluna: inicial;
regras-cor-coluna: reverter;
regras-cor-coluna: reverter-camada;
regras-cor-coluna: desarmar;

```

# Tradução para CSS

`regras-cor-coluna` é traduzido para [`column-rule-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule-color).