O modificador FolEs `flex-fluxo` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que especifica a **direção** de um contêiner flexível, bem como suas definições de **agrupamento**.

# Sintaxe

```foles
/* Fluxo de direção */
flex-flow: linha;
flex-flow: inverter-linha;
flex-flow: coluna;
flex-flow: inverter-coluna;

/* Fluxo de agrupamento */
flex-fluxo: não-agrupar;
flex-fluxo: agrupar;
flex-fluxo: inverter-agrupamento;

/* Fluxos de agrupamento e direção */
flex-fluxo: linha não-agrupar;
flex-fluxo: coluna agrupar;
flex-fluxo: inverter-coluna inverter-agrupamento;

/* Valores globais */
flex-fluxo: herdar;
flex-fluxo: inicial;
flex-fluxo: reverter;
flex-fluxo: reverter-camada;
flex-fluxo: desarmar;

```

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`flex-direção`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-flex-dire%C3%A7%C3%A3o);
* [`flex-agrupar`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-flex-agrupar);

# Tradução para CSS

`flex-fluxo` é traduzido para [`flex-flow`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-flow).