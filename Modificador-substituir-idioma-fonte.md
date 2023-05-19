O modificador FolEs `substituir-idioma-fonte`  controla **o uso de glifos específicos de um idioma** no texto da aplicação.

# Sintaxe

```foles
/* Valores específicos */
substituir-idioma-fonte: normal;

/* Valores do tipo <string> */
substituir-idioma-fonte: "ENG"; /* Utiliza glifos em Inglês */
substituir-idioma-fonte: "TRK"; /* Utiliza glifos em Turco */

/* Valores globais */
substituir-idioma-fonte: herdar;
substituir-idioma-fonte: inicial;
substituir-idioma-fonte: reverter;
substituir-idioma-fonte: reverter-camada;
substituir-idioma-fonte: desarmar;

```

# Tradução para CSS

`substituir-idioma-fonte` é traduzido para [`font-language-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-language-override).