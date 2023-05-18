O modificador FolEs `orientação-texto` define **a orientação dos caracteres de texto em uma linha**. Afeta apenas o texto no modo vertical (quando a propriedade [`modo-escrita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modo-escrita) **não** possui o valor `horizontal`). É útil para controlar a exibição de idiomas que usam script vertical e também para criar cabeçalhos de tabela verticais.

# Sintaxe

```foles
/* Valores específicos */
orientação-texto: misturado;
orientação-texto: de-pé;
orientação-texto: de-lado;
orientação-texto: lateral-direita;
orientação-texto: usar-orientação-glifo;

/* Valores globais */
orientação-texto: herdar;
orientação-texto: inicial;
orientação-texto: reverter;
orientação-texto: reverter-camada;
orientação-texto: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `orientação-texto`
- `orientacao-texto`

# Tradução para CSS

`orientação-texto` é traduzido para [`text-orientation`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-orientation).