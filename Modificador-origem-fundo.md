O modificador FolEs `origem-fundo` define a origem do plano de fundo: do **início** da borda, **dentro da borda** ou **dentro do preenchimento**.

O valor deste modificador é ignorado quando a propriedade [`fixar-fundo`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-fixar-fundo) recebe o valor `fixo`.

# Sintaxe

```foles
/* Valores específicos */
origem-fundo: borda-caixa;
origem-fundo: preenchimento;
origem-fundo: conteúdo-caixa;

/* Valores globais */
origem-fundo: herdar;
origem-fundo: inicial;
origem-fundo: reverter;
origem-fundo: reverter-camada;
origem-fundo: desarmar;

```

# Tradução para CSS

`origem-fundo` é traduzido para [`background-origin`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-origin).