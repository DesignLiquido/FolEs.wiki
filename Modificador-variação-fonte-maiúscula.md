O modificador FolEs `variação-fonte-maiúscula` controla o uso de glifos alternativos **para letras maiúsculas**.

Quando uma determinada fonte inclui glifos de letras maiúsculas de vários tamanhos diferentes, essa propriedade seleciona os mais apropriados. Se os glifos em maiúsculas pequenas não estiverem disponíveis, eles serão renderizados usando glifos em maiúsculas pequenas. Se não estiverem presentes, o navegador os sintetiza a partir dos glifos maiúsculos.

# Sintaxe

```foles
/* Valores específicos */
variação-fonte-maiúscula: normal;
variação-fonte-maiúscula: maiúsculas-pequenas;
variação-fonte-maiúscula: todas-maiúsculas-pequenas;
variação-fonte-maiúscula: maiúsculas-menores;
variação-fonte-maiúscula: todas-maiúsculas-menores;
variação-fonte-maiúscula: misturar;
variação-fonte-maiúscula: título-maiúsculo;

/* Valores globais */
variação-fonte-maiúscula: herdar;
variação-fonte-maiúscula: inicial;
variação-fonte-maiúscula: reverter;
variação-fonte-maiúscula: reverter-camada;
variação-fonte-maiúscula: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `variação-fonte-maiúscula`
- `variacao-fonte-maiuscula`

# Tradução para CSS

`variação-fonte-maiúscula` é traduzido para [`font-variant-caps`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-caps).