O modificador FolEs `posição-legenda` define o posicionamento das legendas a partir da posição de uma referida tabela. Os valores são relativos ao [`modo-escrita`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-modo-escrita) da tabela especificada. 


# Sintaxe

```foles
/* Valores específicos */
posição-legenda: superior;
posição-legenda: inferior;
posição-legenda: início-bloco;
posição-legenda: fim-bloco;
posição-legenda: início-em-linha;
posição-legenda: fim-em-linha;

/* Valores globais */
posição-legenda: herdar;
posição-legenda: inicial;
posição-legenda: reverter;
posição-legenda: reverter-camada;
posição-legenda: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `posição-legenda`
- `posicao-legenda`

# Tradução para CSS

`posição-legenda` é traduzido para [`caption-side`](https://developer.mozilla.org/en-US/docs/Web/CSS/caption-side).