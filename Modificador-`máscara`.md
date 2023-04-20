O modificador FolEs `máscara` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que oculta um elemento (parcial ou totalmente), mascarando ou recortando a imagem em pontos específicos.

# Sintaxe

```foles
/* Keyword values */
máscara: nenhuma;
máscara: auto;
máscara: alfa;
máscara: luminância;
máscara: fonte-correspondente;
máscara: conter;
máscara: cobrir;
máscara: repetir-horizontal;
máscara: repetir-vertical;
máscara: repetir;
máscara: espaçar;
máscara: arredondar;
máscara: não-repetir;
máscara: arredondar;



        "adicionar": "add",
        "subtrair": "subtract",
        "cruzar": "intersect",
        "excluir": "exclude",
        "conteudo-caixa": "content-box",
        "conteúdo-caixa": "content-box",
        "preenchimento-caixa": "padding-box",
        "borda-caixa": "border-box",
        "margem-caixa": "margin-box",
        "completar-caixa": "fill-box",
        "delimitar-caixa": "stroke-box",
        "visualizar-caixa": "view-box",
        "nao-recortar": "no-clip",
        "não-recortar": "no-clip",
        "borda": "border",
        "preenchimento": "padding",
        "conteudo": "content",
        "conteúdo": "content",
        "texto": "text",

/* Valores de imagem */
máscara: url(mask.png); /* Pixel image used as mask */
máscara: url(masks.svg#star); /* Elemento #star contido nos gráficos do arquivo SVG utilizado como máscara */

/* Combined values */
máscara: url(masks.svg#star) luminância; /* Elemento do arquivo SVG utilizado como máscara com luminância */
máscara: url(masks.svg#star) 40px 20px; /* Elemento do arquivo SVG utilizado como máscara e posicionado 40px da região superior e 20px da região esquerda */

/* Valores globais */
máscara: herdar;
máscara: inicial;
máscara: reverter;
máscara: reverter-camada;
máscara: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* `area-mascara`;
* `composicao-mascara`;
* `imagem-mascara`;
* `modo-mascara`;
* `origem-mascara`;
* `posicao-mascara`;
* `repetir-mascara`;
* `tamanho-mascara`;

# Tradução para CSS

`máscara` é traduzido para [`mask`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask).