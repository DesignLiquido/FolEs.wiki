O modificador FolEs `definir-contador` define um [contador CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Counter_Styles/Using_CSS_counters) para um determinado valor. A propriedade manipula o valor dos contadores existentes e só criará novos contadores caso não exista um contador com o nome fornecido no elemento.

# Sintaxe

```foles
/* Define o contador 'meu-contador' para 0 */
definir-contador: meu-contador;

/* Define o contador 'meu-contador' para -1 */
definir-contador: meu-contador -1;

/* Define o 'contador-um' para 1 e o 'contador-dois' para 4 */
definir-contador: contador-um 1 contador-dois 4;

/* Cancela as definições */
definir-contador: nenhum;

/* Valores globais */
definir-contador: herdar;
definir-contador: inicial;
definir-contador: reverter;
definir-contador: reverter-camada;
definir-contador: desarmar;
```

# Tradução para CSS

`definir-contador` é traduzido para [`counter-set`](https://developer.mozilla.org/en-US/docs/Web/CSS/counter-set).