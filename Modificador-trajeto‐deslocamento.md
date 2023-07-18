O modificador FolEs `trajeto-deslocamento` especifica um caminho de movimento para um elemento seguir e define o posicionamento do elemento dentro do contêiner pai ou sistema de coordenadas SVG.


# Sintaxe

```foles
/* Valores específicos */
trajeto-deslocamento: nenhum;
trajeto-deslocamento: margem-caixa;
trajeto-deslocamento: caixa-batida;

/* Valores URL */
trajeto-deslocamento: url(exemplo.svg);

/* Valores globais */
trajeto-deslocamento: herdar;
trajeto-deslocamento: inicial;
trajeto-deslocamento: reverter;
trajeto-deslocamento: reverter-camada;
trajeto-deslocamento: desarmar;

```

# Tradução para CSS

`trajeto-deslocamento` é traduzido para [`offset-path`](https://developer.mozilla.org/en-US/docs/Web/CSS/offset-path).