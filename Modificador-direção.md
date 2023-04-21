O modificador FolEs `direção` define a direção do **texto**, das **colunas de uma tabela** ou de um **conteúdo vazado na direção horizontal**. 

O valor `direita-esquerda` se aplica aos idiomas escritos da direita para a esquerda (como hebraico ou árabe). 

Já o valor `esquerda-direita`, para aqueles escritos da esquerda para a direita (como o inglês e a maioria dos outros idiomas).

# Sintaxe

```foles
/* Valores específicos */
direção: direita-esquerda;
direção: esquerda-direita;

/* Valores globais */
direção: herdar;
direção: inicial;
direção: reverter;
direção: reverter-camada;
direção: desarmar;
```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `direção`
- `direcao`

# Tradução para CSS

`direção` é traduzido para [`direction`](https://developer.mozilla.org/en-US/docs/Web/CSS/direction).