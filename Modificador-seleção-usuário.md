O modificador FolEs `seleção-usuário` controla **se o usuário pode ou não selecionar o texto** da aplicação. Isso não tem nenhum efeito sobre o conteúdo carregado como parte da interface do usuário do navegador, exceto nas caixas de texto.

# Sintaxe

```foles
/* Valores específicos */
seleção-usuário: auto;
seleção-usuário: nenhum;
seleção-usuário: texto;
seleção-usuário: tudo;
seleção-usuário: conter;
seleção-usuário: elemento;

/* Valores globais */
seleção-usuário: herdar;
seleção-usuário: inicial;
seleção-usuário: reverter;
seleção-usuário: reverter-camada;
seleção-usuário: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `seleção-usuário`
- `selecao-usuario`

# Tradução para CSS

`seleção-usuário` é traduzido para [`user-select`](https://developer.mozilla.org/en-US/docs/Web/CSS/user-select).