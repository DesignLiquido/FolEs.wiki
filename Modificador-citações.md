O modificador FolEs `citações` define **como o navegador deve renderizar as citações destacadas entre aspas**. Para que as aspas sejam adicionadas, a propriedade `conteúdo` deve possuir um dos valores: `abrir-aspas` ou `fechar-aspas`.


# Sintaxe

```foles
/* Valores específicos */
citações: auto;
citações: nenhum;

/* Valores <string> */
citações: "«" "»"; 
citações: "«" "»" "‹" "›";

/* Valores globais */
citações: herdar;
citações: inicial;
citações: reverter;
citações: reverter-camada;
citações: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `citações`
- `citacoes`

# Tradução para CSS

`citações` é traduzido para [`quotes`](https://developer.mozilla.org/en-US/docs/Web/CSS/quotes).