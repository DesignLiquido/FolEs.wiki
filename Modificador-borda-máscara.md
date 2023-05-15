O modificador FolEs `borda-máscara` é uma propriedade de [atribuição abreviada](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) que permite criar uma máscara ao longo da borda de um elemento. 

# Sintaxe

```foles
/* origem | fatiar */
borda-máscara: url("border-mask.png") 25;

/* origem | fatiar | repetição */
borda-máscara: url("border-mask.png") 25 espaçar;

/* origem | fatiar | largura */
borda-máscara: url("border-mask.png") 25 / 35px;

/* origem | fatiar | largura | início | repetição | modo */
borda-máscara: url("border-mask.png") 25 / 35px / 12px espaçar alpha;

/* Valores globais */
borda-máscara: herdar;
borda-máscara: inicial;
borda-máscara: reverter;
borda-máscara: reverter-camada;
borda-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `borda-máscara`
- `borda-mascara`

# Atribuição Abreviada
Esta propriedade é um atalho para as seguintes propriedades FolEs:
* [`modo-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modo-borda-m%C3%A1scara);
* [`início-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-in%C3%ADcio-borda-m%C3%A1scara);
* [`repetição-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-repeti%C3%A7%C3%A3o-borda-m%C3%A1scara);
* [`fatiar-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-fatiar-borda-m%C3%A1scara);
* [`origem-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-origem-borda-m%C3%A1scara);
* [`largura-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-largura-borda-m%C3%A1scara);

# Tradução para CSS

`borda-em-bloco` é traduzido para [`mask-border`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-border).