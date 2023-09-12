O modificador FolEs `cor-barra-rolagem` define a cor da **faixa** da barra de rolagem e do **polegar**.

A **faixa** refere-se ao **plano de fundo** da barra de rolagem, que geralmente é fixo, independentemente da posição de rolagem.

O **polegar** refere-se **à parte móvel** da barra de rolagem, que geralmente flutua no topo da trilha.

# Sintaxe

```foles
/* Valores específicos */
cor-barra-rolagem: auto;

/* Valores do tipo cor */
cor-barra-rolagem: verde;
cor-barra-rolagem: #f60ab3;

/* Valores duplos do tipo cor */
cor-barra-rolagem: verde azul; /* O primeiro valor refere-se à faixa, e o segundo, ao polegar */

/* Valores globais */
cor-barra-rolagem: herdar;
cor-barra-rolagem: inicial;
cor-barra-rolagem: reverter;
cor-barra-rolagem: reverter-camada;
cor-barra-rolagem: desarmar;

```

# Tradução para CSS

`cor-barra-rolagem` é traduzido para [`scrollbar-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-color).