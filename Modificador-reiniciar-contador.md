O modificador FolEs `reiniciar-contador` redefine um [contador CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Counter_Styles/Using_CSS_counters) para um determinado valor. Esta propriedade criará um novo contador ou um contador invertido com o nome fornecido no elemento especificado.

Os contadores normais têm um valor inicial padrão de 0. Os contadores invertidos destinam-se a contagem regressiva e têm um valor inicial padrão definido para o número de elementos no nível atual. 

O valor de um contador é aumentado ou diminuído usando a propriedade [`incrementar-contador`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-incrementar-contador), e o valor de um contador existente pode ser definido usando a propriedade [`definir-contador`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-definir-contador).

# Sintaxe

```foles
/* Valores específicos */
reiniciar-contador: nenhum;

/* Reinicia o contador 'my-counter' para 0 */
reiniciar-contador: my-counter;

/* Reinicia o contador 'my-counter' para -3 */
reiniciar-contador: my-counter -3;

/* Valores globais */
reiniciar-contador: herdar;
reiniciar-contador: inicial;
reiniciar-contador: reverter;
reiniciar-contador: reverter-camada;
reiniciar-contador: desarmar;

```

# Tradução para CSS

`reiniciar-contador` é traduzido para [`counter-reset`](https://developer.mozilla.org/en-US/docs/Web/CSS/counter-reset).