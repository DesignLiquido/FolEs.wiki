O modificador FolEs `quebrar-antes` define como as **quebras** de página, de coluna ou de região **devem se comportar antes de uma caixa**. Se não houver nenhuma caixa gerada, a propriedade será ignorada.

# Sintaxe

```foles
/* Valores específicos */
quebrar-antes: auto;
quebrar-antes: evitar;
quebrar-antes: sempre;
quebrar-antes: tudo;

/* Valores de quebra de página */
quebrar-antes: evitar-página;
quebrar-antes: página;
quebrar-antes: esquerda;
quebrar-antes: direita;
quebrar-antes: frente;
quebrar-antes: verso;

/* Valores de quebra de coluna */
quebrar-antes: evitar-coluna;
quebrar-antes: coluna;

/* Valores de quebra de região */
quebrar-antes: evitar-região;
quebrar-antes: região;

/* Valores globais */
quebrar-antes: herdar;
quebrar-antes: inicial;
quebrar-antes: reverter;
quebrar-antes: reverter-camada;
quebrar-antes: desarmar;

```

# Tradução para CSS

`quebrar-antes` é traduzido para [`break-before`](https://developer.mozilla.org/en-US/docs/Web/CSS/break-before).