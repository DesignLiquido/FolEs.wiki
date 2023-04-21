O modificador FolEs `cursor` define o cursor do mouse para mostrar **quando o ponteiro do mouse estiver sobre um elemento**.

A configuração do cursor deve informar aos usuários sobre as operações do mouse que podem ser executadas no local atual, incluindo: seleção de texto, ativação de ajuda ou menus de contexto, cópia de conteúdo, redimensionamento de tabelas e assim por diante. Você pode especificar o tipo de cursor usando uma palavra-chave ou carregar um ícone específico para usar.

# Sintaxe

```foles
/* Valores específicos */
cursor: auto;
cursor: indicador;

/* … */
cursor: afastar;

/* Link URL com palavra reservada */
cursor: url(hand.cur), indicador;

/* Valores globais */
cursor: herdar;
cursor: inicial;
cursor: reverter;
cursor: reverter-camada;
cursor: desarmar;
```

# Tradução para CSS

`cursor` é traduzido para [`cursor`](https://developer.mozilla.org/en-US/docs/Web/CSS/cursor).