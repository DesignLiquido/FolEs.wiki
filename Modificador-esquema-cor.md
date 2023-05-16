O modificador FolEs `esquema-cor` permite que um elemento indique **em quais esquemas de cores** ele pode ser renderizado.

Escolhas comuns para esquemas de cores do sistema operacional são "claro" e "escuro" ou "modo diurno" e "modo noturno". Quando um usuário seleciona um desses esquemas de cores, o sistema operacional faz ajustes na interface do usuário. Isso inclui controles de formulário, barras de rolagem e os valores usados ​​das cores do sistema CSS.

# Sintaxe

```foles
/* Valores específicos */
esquema-cor: auto;
esquema-cor: normal;
esquema-cor: claro;
esquema-cor: escuro;
esquema-cor: claro escuro;
esquema-cor: apenas claro;

/* Valores globais */
esquema-cor: herdar;
esquema-cor: inicial;
esquema-cor: reverter;
esquema-cor: reverter-camada;
esquema-cor: desarmar;

```

# Tradução para CSS

`esquema-cor` é traduzido para [`color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme).