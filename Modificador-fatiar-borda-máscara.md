O modificador FolEs `fatiar-borda-máscara` **divide em regiões** a imagem definida pela propriedade [`origem-borda-máscara`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-origem-borda-m%C3%A1scara). Essas regiões são usadas para formar os componentes da [borda da máscara](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-border) de um elemento .

# Sintaxe

```foles
/* Todos os lados */
fatiar-borda-máscara: 30%;

/* superior e inferior | esquerda e direita */
fatiar-borda-máscara: 10% 30%;

/* superior | esquerda e direita | inferior */
fatiar-borda-máscara: 30 30% 45;

/* superior | direita | inferior | esquerda */
fatiar-borda-máscara: 7 12 14 5;

/* Usando o valor específico `preencher` */
fatiar-borda-máscara: 10% preencher 7 12;

/* Valores globais */
fatiar-borda-máscara: herdar;
fatiar-borda-máscara: inicial;
fatiar-borda-máscara: reverter;
fatiar-borda-máscara: reverter-camada;
fatiar-borda-máscara: desarmar;

```

# Tradução para CSS

`fatiar-borda-máscara` é traduzido para [`mask-border-slice`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-border-slice).