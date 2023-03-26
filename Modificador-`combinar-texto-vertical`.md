O modificador FolEs `combinar-texto-vertical` define a combinação de caracteres no espaço de um único caractere. Se o texto combinado for maior que `1em`, o agente do usuário deve ajustar o conteúdo em `1em`. Esta propriedade só tem efeito no **modo de escrita vertical**.

# Sintaxe

```foles
/* Valores específicos */
combinar-texto-vertical: tudo;
combinar-texto-vertical: nenhum;

/* Valores de dígito */
combinar-texto-vertical: dígitos;      /* encaixa 2 dígitos horizontais consecutivos dentro do texto vertical */
combinar-texto-vertical: dígitos 4;      /* encaixa 4 dígitos horizontais consecutivos dentro do texto vertical */

/* Valores globais */
combinar-texto-vertical: herdar;
combinar-texto-vertical: inicial;
combinar-texto-vertical: reverter;
combinar-texto-vertical: reverter-camada;
combinar-texto-vertical: desarmar;

```

# Tradução para CSS

`combinar-texto-vertical` é traduzido para [`text-combine-upright`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-combine-upright).