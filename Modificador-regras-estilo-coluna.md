O modificador FolEs `regras-estilo-coluna` define **o estilo da linha** desenhada entre as colunas em um layout de várias colunas.


# Sintaxe

```foles
/* Valores específicos */
regras-estilo-coluna: tracejado;
regras-estilo-coluna: tracejado;
regras-estilo-coluna: tracejado;
regras-estilo-coluna: tracejado;
regras-estilo-coluna: tracejado;

    "": "dashed",
    "pontilhado": "dotted",
    "entalhado": "groove",
    "solido": "solid",
    "sólido": "solid",
    "duplicado": "double",
    "sulcado": "ridge",
    "embutido": "inset",
    "saltado": "outset",
    "escondido": "hidden",
    "nenhum": "none",

/* Valores globais */
regras-estilo-coluna: herdar;
regras-estilo-coluna: inicial;
regras-estilo-coluna: reverter;
regras-estilo-coluna: reverter-camada;
regras-estilo-coluna: desarmar;

```

# Tradução para CSS

`regras-estilo-coluna` é traduzido para [`column-rule-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule-style).