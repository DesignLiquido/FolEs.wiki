O modificador FolEs `ajuste-cor-forçado` permite que os navegadores desativem determinados elementos do modo de cores forçadas. Isso restaura o controle desses valores para o CSS.

# Sintaxe

```foles
/* Valores específicos */
ajuste-cor-forçado: auto;        /* As cores do elemento são ajustadas pelo navegador */
ajuste-cor-forçado: nenhum;      /* As cores do elemento não são ajustadas pelo navegador */

/* Valores globais */
ajuste-cor-forçado: herdar;
ajuste-cor-forçado: inicial;
ajuste-cor-forçado: reverter;
ajuste-cor-forçado: reverter-camada;
ajuste-cor-forçado: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `ajuste-cor-forçado`;
- `ajuste-cor-forcado`;

# Tradução para CSS

`ajuste-cor-forçado` é traduzido para [`forced-color-adjust`](https://developer.mozilla.org/en-US/docs/Web/CSS/forced-color-adjust).