O modificador FolEs `renderização-texto` fornece informações ao mecanismo de renderização sobre **o que otimizar** ao renderizar texto.

O navegador faz compensações entre velocidade, legibilidade e precisão geométrica.

# Sintaxe

```foles
/* Valores específicos */
renderização-texto: auto;
renderização-texto: otimizarVelocidade;
renderização-texto: otimizarLegibilidade;
renderização-texto: precisãoGeométrica;

/* Valores globais */
renderização-texto: herdar;
renderização-texto: inicial;
renderização-texto: reverter;
renderização-texto: reverter-camada;
renderização-texto: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `renderização-texto`
- `renderizacao-texto`

# Tradução para CSS

`renderização-texto` é traduzido para [`text-rendering`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-rendering).