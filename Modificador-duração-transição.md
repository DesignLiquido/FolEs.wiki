O modificador FolEs `duração-transição` define **o tempo** que uma animação de transição **deve levar para ser concluída**. Por padrão, o valor é `0s`, o que significa que nenhuma animação ocorrerá.

# Sintaxe

```foles
/* Valores específicos */
duração-transição: 6s;
duração-transição: 120ms;
duração-transição: 1s, 15s;
duração-transição: 10s, 30s, 230ms;

/* Valores globais */
duração-transição: herdar;
duração-transição: inicial;
duração-transição: reverter;
duração-transição: reverter-camada;
duração-transição: desarmar;
```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `duração-transição`
- `duracao-transicao`

# Tradução para CSS

`duração-transição` é traduzido para [`transition-duration`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-duration).