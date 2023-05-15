O modificador FolEs `ajustar-objeto` define como o conteúdo de um [elemento substituído](https://developer.mozilla.org/en-US/docs/Web/CSS/Replaced_element), como uma [imagem](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img) ou um [vídeo](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video) deve ser **redimensionado para caber em seu contêiner**.
 
Você pode alterar o alinhamento do conteúdo do elemento substituído dentro da caixa do elemento usando a propriedade [`posição-objeto`](https://github.com/DesignLiquido/FolEs/wiki/Modificador-posi%C3%A7%C3%A3o-objeto).

# Sintaxe

```foles
/* Valores específicos */
ajustar-objeto: preencher;
ajustar-objeto: contém;
ajustar-objeto: cobrir;
ajustar-objeto: nenhum;
ajustar-objeto: diminuir-escala;

/* Valores globais */
ajustar-objeto: herdar;
ajustar-objeto: inicial;
ajustar-objeto: reverter;
ajustar-objeto: reverter-camada;
ajustar-objeto: desarmar;
```

# Tradução para CSS

`ajustar-objeto` é traduzido para [`object-fit`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit).