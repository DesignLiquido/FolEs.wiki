O modificador FolEs `altura` **especifica a altura de um elemento**. Por padrão, a propriedade define a altura da [área do conteúdo](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Introduction_to_the_CSS_box_model#content_area). Porém, caso a propriedade [`tamanho-caixa`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-caixa) receba o valor `borda-caixa`, o modificador irá definir a altura da [área da borda](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Introduction_to_the_CSS_box_model#border_area) do elemento.

# Sintaxe

```foles
/* Valores de comprimento */
altura: 120px;
altura: 10em;
altura: 100vh;

/* Valores percentuais */
altura: 75%;

/* Valores específicos */
altura: conteúdo-máximo;
altura: conteúdo-mínimo;
altura: auto;

/* Valores globais */
altura: herdar;
altura: inicial;
altura: reverter;
altura: reverter-camada;
altura: desarmar;

```

# Tradução para CSS

`altura` é traduzido para [`height`](https://developer.mozilla.org/en-US/docs/Web/CSS/height).