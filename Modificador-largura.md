O modificador FolEs `largura` define a largura de um elemento. Por padrão, o modificador define a largura da [área de conteúdo](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Introduction_to_the_CSS_box_model#content_area), mas se o valor da propriedade [`tamanho-caixa`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-tamanho-caixa) for definido como `borda-caixa`, esse modificador passa a definir a largura da [área de borda](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Introduction_to_the_CSS_box_model#border_area) de um elemento.


# Sintaxe

```foles
/* Valores de comprimento */
largura: 300px;
largura: 25em;

/* Valores percentuais */
largura: 75%;

/* Valores específicos */
largura: auto;
largura: conteúdo-máximo;
largura: conteúdo-mínimo;

/* Valores globais */
largura: herdar;
largura: inicial;
largura: reverter;
largura: reverter-camada;
largura: desarmar;
```

# Tradução para CSS

`largura` é traduzido para [`width`](https://developer.mozilla.org/en-US/docs/Web/CSS/width).