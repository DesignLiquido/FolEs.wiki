O modificador FolEs `contém` indica que um elemento e seu conteúdo são, tanto quanto possível, **independentes do resto da árvore do documento**. A contenção permite isolar uma subseção do DOM, fornecendo benefícios de desempenho e limitando os cálculos de layout, estilo, pintura, tamanho ou qualquer combinação a uma subárvore DOM, em vez da página inteira. A contenção também pode ser usada para definir o escopo de propriedades com contadores e citações CSS.

# Sintaxe

```foles
/* Valores específicos */
contém: nenhum;
contém: estrito;
contém: modo-conteúdo;
contém: tamanho;
contém: tamanho-alinhado;
contém: layout;
contém: estilo;
contém: pintar;

/* Valores globais */
contém: herdar;
contém: inicial;
contém: reverter;
contém: reverter-camada;
contém: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `contém`;
- `contem`;

# Tradução para CSS

`contém` é traduzido para [`contain`](https://developer.mozilla.org/en-US/docs/Web/CSS/contain).