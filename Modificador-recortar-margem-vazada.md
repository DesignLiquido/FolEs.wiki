O modificador FolEs `recortar-margem-vazada` determina o quão fora de seus limites um elemento pode ser pintado antes de ser recortado. Para que esse modificador tenha efeito sobre um elemento, é necessário que a propriedade [`vazamento`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-vazamento) possua o valor `recortar`. O limite definido por essa propriedade é chamado de _borda de corte de estouro_ da caixa.


# Sintaxe

```foles
/* Valores específicos */
recortar-margem-vazada: 20px;
recortar-margem-vazada: 1em;

/* Valores globais */
recortar-margem-vazada: herdar;
recortar-margem-vazada: inicial;
recortar-margem-vazada: reverter;
recortar-margem-vazada: reverter-camada;
recortar-margem-vazada: desarmar;

```

# Tradução para CSS

`recortar-margem-vazada` é traduzido para [`overflow-clip-margin`](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-clip-margin).