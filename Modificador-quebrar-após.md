O modificador FolEs `quebrar-após` define como as **quebras** de página, de coluna ou de região **devem se comportar após de uma caixa**. Se não houver nenhuma caixa gerada, a propriedade será ignorada.

# Sintaxe

```foles
/* Valores específicos */
quebrar-após: auto;
quebrar-após: evitar;
quebrar-após: sempre;
quebrar-após: tudo;

/* Valores de quebra de página */
quebrar-após: evitar-página;
quebrar-após: página;
quebrar-após: esquerda;
quebrar-após: direita;
quebrar-após: frente;
quebrar-após: verso;

/* Valores de quebra de coluna */
quebrar-após: evitar-coluna;
quebrar-após: coluna;

/* Valores de quebra de região */
quebrar-após: evitar-região;
quebrar-após: região;

/* Valores globais */
quebrar-após: herdar;
quebrar-após: inicial;
quebrar-após: reverter;
quebrar-após: reverter-camada;
quebrar-após: desarmar;

```
# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `quebrar-após`
- `quebrar-apos`

# Tradução para CSS

`quebrar-após` é traduzido para [`break-after`](https://developer.mozilla.org/en-US/docs/Web/CSS/break-after).