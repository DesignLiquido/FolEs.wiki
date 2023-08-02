O modificador FolEs `nome-animação` especifica os nomes de uma ou mais regras **que descrevem a animação a ser aplicada a um elemento**. Várias regras de arroba são especificadas como uma lista de nomes separados por vírgula. Se o nome especificado não corresponder a nenhuma regra, nenhuma propriedade será animada.


# Sintaxe

```foles
/* Valores específicos */
nome-animação: nenhum;

/* Valores personalizados */
nome-animação: teste_05;

/* Valores globais */
nome-animação: herdar;
nome-animação: inicial;
nome-animação: reverter;
nome-animação: reverter-camada;
nome-animação: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `nome-animação`
- `nome-animacao`

# Tradução para CSS

`nome-animação` é traduzido para [`animation-name`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-name).