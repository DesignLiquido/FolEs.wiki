O modificador FolEs `transformar-texto` especifica **como capitalizar o texto** de um elemento. Ele pode ser usado para fazer o texto aparecer em letras maiúsculas ou minúsculas, ou com cada palavra em maiúscula. Também pode ajudar a melhorar a legibilidade do texto do tipo ruby.


# Sintaxe

```foles
/* Valores específicos */
transformar-texto: nenhum;
transformar-texto: capitalizar;
transformar-texto: maiúsculo;
transformar-texto: minúsculo;
transformar-texto: largura-cheia;
transformar-texto: tamanho-completo-kana;

/* Valores globais */
transformar-texto: herdar;
transformar-texto: inicial;
transformar-texto: reverter;
transformar-texto: reverter-camada;
transformar-texto: desarmar;

```

# Tradução para CSS

`transformar-texto` é traduzido para [`text-transform`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-transform).