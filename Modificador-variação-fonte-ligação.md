O modificador FolEs `variação-fonte-ligação` controla quais [ligaduras](https://developer.mozilla.org/en-US/docs/Glossary/Ligature) e formas contextuais são usadas no conteúdo textual dos elementos aos quais ela se aplica. Isso leva a formas mais harmonizadas no texto resultante.

# Sintaxe

```foles
/* Valores específicos */
variação-fonte-ligação: normal;
variação-fonte-ligação: nenhuma;
variação-fonte-ligação: ligações-comuns;
variação-fonte-ligação: sem-ligações-comuns;
variação-fonte-ligação: ligações-discretas;
variação-fonte-ligação: sem-ligações-discretas;
variação-fonte-ligação: ligações-históricas;
variação-fonte-ligação: sem-ligações-históricas;
variação-fonte-ligação: contextual;
variação-fonte-ligação: não-contextual;

/* Valores globais */
variação-fonte-ligação: herdar;
variação-fonte-ligação: inicial;
variação-fonte-ligação: reverter;
variação-fonte-ligação: reverter-camada;
variação-fonte-ligação: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `variação-fonte-ligação`
- `variacao-fonte-ligacao`

# Tradução para CSS

`variação-fonte-ligação` é traduzido para [`font-variant-ligatures`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-ligatures).