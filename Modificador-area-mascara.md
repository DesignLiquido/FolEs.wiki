O modificador FolEs `área-máscara` determina a área que é afetada por uma máscara. O conteúdo pintado de um elemento deve ser restrito a esta área. 

# Sintaxe

```foles
/* Valores geométricos */
área-máscara: conteúdo-caixa;
área-máscara: preenchimento-caixa;
área-máscara: borda-caixa;
área-máscara: margem-caixa;
área-máscara: completar-caixa;
área-máscara: delimitar-caixa;
área-máscara: visualizar-caixa;

/* Valores específicos */
área-máscara: não-recortar;

/* Valores específicos não-padronizados */
área-máscara: borda;
área-máscara: preenchimento;
área-máscara: modo-conteúdo;
área-máscara: texto;

/* Múltiplos valores */
área-máscara: preenchimento-caixa, não-recortar;
área-máscara: visualizar-caixa, preenchimento-caixa, borda-caixa;

/* Valores globais */
área-máscara: herdar;
área-máscara: inicial;
área-máscara: reverter;
área-máscara: reverter-camada;
área-máscara: desarmar;

```

# Propriedade FolEs
Há duas nomenclaturas válidas para referenciar este modificador, sendo elas:
- `área-máscara`;
- `area-mascara`;

# Tradução para CSS

`área-máscara` é traduzido para [`mask-clip`](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-clip).