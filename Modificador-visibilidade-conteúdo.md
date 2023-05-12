O modificador FolEs `visibilidade-conteúdo` controla **se um elemento renderiza ou não seu conteúdo**, além de forçar um forte conjunto de contenções, permitindo que os agentes do usuário omitam potencialmente grandes faixas de layout e o trabalho de renderização até que seja necessário. Ele permite que o agente do usuário pule o trabalho de renderização de um elemento (incluindo layout e pintura) até que seja necessário — o que torna o carregamento da página inicial muito mais rápido.

# Sintaxe

```foles
/* Valores específicos */
visibilidade-conteúdo: auto;
visibilidade-conteúdo: visível;
visibilidade-conteúdo: escondido;

/* Valores globais */
visibilidade-conteúdo: herdar;
visibilidade-conteúdo: inicial;
visibilidade-conteúdo: reverter;
visibilidade-conteúdo: reverter-camada;
visibilidade-conteúdo: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `visibilidade-conteúdo`
- `visibilidade-conteudo`

# Tradução para CSS

`visibilidade-conteúdo` é traduzido para [`content-visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility).