O modificador FolEs `alinhar-conteúdo` define a distribuição entre e ao redor dos items do conteúdo do eixo transversal de uma [flexbox](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_Flexible_Box_Layout) ou do eixo de bloco de uma [grade](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_Grid_Layout).

# Sintaxe

```foles
/* Alinhamento posicional básico */
/* O modificador não aceita os valores 'esquerda' e 'direita' */
alinhar-conteúdo: centro;      /* Empacota itens no centro */
alinhar-conteúdo: início;      /* Empacota itens no começo */
alinhar-conteúdo: fim;         /* Empacota itens no final */
alinhar-conteúdo: flex-início; /* Empacota itens flex no começo */
alinhar-conteúdo: flex-fim;    /* Empacota itens flex no final */

/* Alinhamento normal */
alinhar-conteúdo: normal;

/* Alinhamento usando linha-base */
alinhar-conteúdo: linha-base;
alinhar-conteúdo: primeiro linha-base;
alinhar-conteúdo: último linha-base;

/* Alinhamento distribuído */
alinhar-conteúdo: espaço-entre; /* Distribua os itens uniformemente
                                  O primeiro item está nivelado com o início,
                                  o último está nivelado com o final */
alinhar-conteúdo: espaço-ao-redor;  /* Distribua os itens uniformemente
                                  Os itens têm um espaço de metade do tamanho
                                  em qualquer extremidade */
alinhar-conteúdo: espaço-uniforme;  /* Distribua os itens uniformemente
                                  Os itens têm espaço igual ao seu redor */
alinhar-conteúdo: esticar;       /* Distribua os itens uniformemente
                                  Esticar itens de tamanho 'automático' para caber
                                  no contêiner */

/* Alinhamento com vazamento */
alinhar-conteúdo: seguro centro;
alinhar-conteúdo: inseguro centro;

/* Valores globais */
alinhar-conteúdo: herdar;
alinhar-conteúdo: inicial;
alinhar-conteúdo: reverter;
alinhar-conteúdo: reverter-camada;
alinhar-conteúdo: desarmar;
```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `alinhar-conteúdo`;
- `alinhar-conteudo`;

# Tradução para CSS

`alinhar-conteúdo` é traduzido para [`align-content`](https://developer.mozilla.org/pt-BR/docs/Web/CSS/align-content).