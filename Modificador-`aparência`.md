O modificador FolEs `aparência` define a altura mínima de um elemento. Dessa forma, o valor da propriedade `altura` nunca será menor do que o valor especificado para esse modificador.

# Sintaxe

```foles
/* Valores básicos */
aparência: nenhum;
aparência: auto;
aparência: botão-menu;
aparência: campo-texto;

/* Valores 'auto' - todos os valores abaixo possuem o mesmo comportamento do valor 'auto' */
aparência: auto;
aparência: auto;
aparência: auto;
aparência: auto;
aparência: auto;

        "botão": "button",
        "caixa-selecao": "checkbox",
        "caixa-seleção": "checkbox",
        "caixa-listagem": "listbox",
        "lista-menu": "menulist",
        "metro": "meter",
        "barra-progresso": "progress-bar",
        "apertar-botao": "push-button",
        "apertar-botão": "push-button",
        "radio": "radio",
        "campo-busca": "searchfield",
        "deslizar-horizontal": "slider-horizontal",
        "botao-quadrado": "square-button",
        "botão-quadrado": "square-button",
        "area-texto": "textarea",
        "área-texto": "textarea",

/* Valores globais */
aparência: herdar;
aparência: inicial;
aparência: reverter;
aparência: reverter-camada;
aparência: desarmar;

```

# Tradução para CSS

`aparência` é traduzido para [`appearance`](https://developer.mozilla.org/en-US/docs/Web/CSS/appearance).