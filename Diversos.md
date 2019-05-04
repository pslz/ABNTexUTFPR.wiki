## Comentários

Para fazer um comentário em um arquivo .tex é utilizado o símbolo de `%` antes do texto. Desse modo, todo o texto que for digitado após esse sinal será visível no editor do projeto, mas não será exibido no PDF gerado. Esse tipo de comando é interessante para criar comentários e lembretes do conteúdo do projeto

### Exemplo

`% Esse é um comentário que não será exibido no PDF`

O código acima, colado em qualquer parte de um documento .tex, não será exibido no PDF gerado.

E uma vez que o sinal de porcentagem (`%`) é utilizado para fazer comentários em um arquivo `.tex`, caso você precise que o sinal % apareça no seu texto, você usa `\%`. 

Essa barra (`\`) indica que é o que vem a seguir um caractere ou termo especial no texto, e que portanto deve ser "impresso" da maneira que você está digitando. Isso vale para caracteres como `$`, `#`, `&`, entre outros.

Para mais exemplos de caracteres especiais acesse [Wikibooks - Caracteres Especiais](https://en.wikibooks.org/wiki/LaTeX/Special_Characters)

## Notas

* `\todo{Nota}` - Para inserir notas nas margens do PDF.

![Nota na margem da página](https://i.imgur.com/DX4bbXj.png)

* `\todo[inline]{Texto da Nota}`- Para inserir uma nota que é inserida no corpo do texto mas com uma caixa para identificar que não é parte do corpo do texto.

![Nota longa](https://i.imgur.com/phE2RyI.png)

## Label (Rótulo) e Ref

### Label
Usado para praticamente qualquer elemento do texto que você deseje referenciar depois como capítulos, seções, tabelas e figuras.

A estrutura básica de um label é:

```
\label{IDENTIFICADOR}
```

### Ref

Para referenciar o elemento que possui um **label(rótulo)**, pelo seu indicador **numérico** você usa o seguinte comando:
```
\ref{IDENTIFICADOR}
```

Caso você deseje referenciar o elemento pelo **nome** dele, use o comando:
```
\nameref{IDENTIFICADOR}
```

E caso você deseje referenciar o elemento pelo seu **indicador numérico e o número da página** em que ele se encontra, você usa o comando:
```
\vref{IDENTIFICADOR}
```
É importante que você inclua a biblioteca `\usepackage{varioref}` no arquivo `base.tex`, caso deseje utilizar o comando `\vref`
