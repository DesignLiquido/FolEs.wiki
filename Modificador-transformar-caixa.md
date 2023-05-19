O modificador FolEs `transformar-caixa` define **a caixa de layout** à qual se relacionam às propriedades: [`coordenadas`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-coordenadas), [`escala`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-escala), [`girar`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-girar), `transformar`, [`transformar-origem`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-transformar-origem) e às demais propriedades individuais de transformação.

# Sintaxe

```foles
/* Valores específicos */
transformar-caixa: conteúdo-caixa;
transformar-caixa: borda-caixa;
transformar-caixa: completar-caixa;
transformar-caixa: delimitar-caixa;
transformar-caixa: visualizar-caixa;

/* Valores globais */
transformar-caixa: herdar;
transformar-caixa: inicial;
transformar-caixa: reverter;
transformar-caixa: reverter-camada;
transformar-caixa: desarmar;

```

# Tradução para CSS

`transformar-caixa` é traduzido para [`transform-box`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-box).