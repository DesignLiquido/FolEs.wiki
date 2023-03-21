O modificador FolEs `alinhar-encaixe-rolagem-mouse` especifica a posição de permanência de um bloco no contêiner pai. Normalmente o contêiner pai tem vários elementos dentro, e os demais elementos não são visíveis. Ao rolar a barra para qualquer posição para ver os demais elementos e soltar, o bloco marcado como de encaixe se encaixa na posição definida pelo valor do modificador.

Os dois valores especificam o alinhamento de encaixe no eixo do bloco e no eixo embutido, respectivamente. Se apenas um valor for especificado, o segundo valor será padronizado para o mesmo valor.

# Sintaxe

```foles
/* Valores específicos */
alinhar-encaixe-rolagem-mouse: nenhum;
alinhar-encaixe-rolagem-mouse: inicio fim; /* quando dois valores definidos, sendo o primeiro o bloco, o segundo em linha */
alinhar-encaixe-rolagem-mouse: centro;

/* Valores globais */
alinhar-encaixe-rolagem-mouse: herdar;
alinhar-encaixe-rolagem-mouse: inicial;
alinhar-encaixe-rolagem-mouse: reverter;
alinhar-encaixe-rolagem-mouse: reverter-camada;
alinhar-encaixe-rolagem-mouse: desarmar;
```

# Tradução para CSS

`alinhar-encaixe-rolagem-mouse` é traduzido para [`scroll-snap-align`](https://developer.mozilla.org/pt-BR/docs/Web/CSS/scroll-snap-align).
