# O que é LaTeX

"Antes de saber o que é o LaTeX é preciso conhecer o TEX. O TEX é um programa criado por Donald Knuth na década de 70 com a finalidade de aumentar a qualidade de impressão com base nas impressoras da época e é utilizado para processar textos e fórmulas matemáticas" (UFRJ, 2004, p. 3).

"LaTeX é um programa que reúne comandos que utilizam o TEX como base de processamento e foi criado por Leslie Lamport na década de 80 com o objetivo de facilitar o uso do TEX através de comandos para diferentes funções" (UFRJ, 2004, p. 3).


# Estrutura de Projetos LaTeX

A estrutura básica de um projeto LaTeX envolve os comandos `\documentclass{ }`, `\begin{document}` e `\end{document}`.

* `\documentclass[11pt,twoside,a4paper]{article}` - O comando `\documentclass{ }` geralmente indica, por meio de dados informados nos colchetes `[ ]`, as propriedades gerais do documento, como tamanho de fonte, se é frente e verso ou não, idioma principal, tamanho do papel, se coluna dupla ou não, entre outros. Entre as chaves `{ }` normalmente é informado o tipo de documento, que pode ser um criado especificamente para atender uma demanda, como o caso do `abntex2`. Os principais tipos de documento são:

   * article - Para artigos em revistas científicas, apresentações, relatórios curtos, documentação do programa, convites, entre outros.

   * report - Para relatórios mais longos contendo vários capítulos, pequenos livros, tese, entre outros.

   * book - Para livros completos.

   * slides - Para slides. A classe usa grandes letras sans serif.

   * letter - Para escrever cartas.

* `\begin{document}` e `\end{document}` - Entre esses dois comandos, geralmente é inserido todos os elementos, ou corpo, do projeto.

A seguir um exemplo de estrutura

```
\documentclass[11pt,twoside,a4paper]{article}

\begin{document}

    Aqui vai todo o conteúdo do projeto

\end{document}
```

### As bibliotecas ou Pacotes

As bibliotecas são utilizadas quando você quer fazer algo que o LaTeX básico não consegue. Como incluir gráficos, texto colorido, imagens, entre outras coisas. Para fazer isso você pode incluir uma biblioteca ou pacote. "Alguns pacotes vêm com a distribuição base LaTeX. Outros são fornecidos separadamente. As distribuições modernas de TeX vêm com uma grande quantidade de pacotes pré-instalados." (Wikibooks, 2018) 

O comando para usar um pacote é o `\usepackage{ }`.

O comando das bibliotecas, assim como `\documentclass{ }`, possui várias propriedades que variam de acordo com a biblioteca instalada. A seguir a estrutura básica desse sistema:

`\usepackage[opção1,opção2,opção3]{"NOME_DA_BIBLIOTECA"}`


# Prós e Contras

Esse pontos foram retirados do site [Academia StackExchange](https://academia.stackexchange.com/questions/5414/what-are-the-advantages-or-disadvantages-of-using-latex-for-writing-scientific-p)

## Pontos positivos ao utilizar o LaTeX

* Facilidade em renumerar e reordenar referências cruzadas e bibliografia, uma vez que geralmente isso é feito automaticamente.

* Separação do conteúdo de sua formatação.

* Facilidade em incluir fórmulas matemáticas e símbolos

* Você não se preocupa com a formatação, ela é gerada automaticamente. Então você "só escreve".



## Pontos negativos ao utilizar o LaTeX

* Não exporta para .doc ou .odt, o que pode ser um problema para pessoas que gostariam de ter seus projetos nesse formato. (Algumas ferramentas, como o [pandoc](http://pandoc.org/index.html) faz a conversão de projetos LaTeX para doc, mas a formatação não segue todas as regras do PDF gerado pelo LaTeX)

* Curva de aprendizado mais acentuada do que o básico de editores do Pacote Micrisoft Office ou OpenOffice.

* Alterações no layout ou formatação podem exigir conhecimento específico do funcionamento de propriedades e bibliotecas do LaTeX

***

**Referências**

UFRJ, 2004. Apostila de LaTeX. Disponível em: <http://each.uspnet.usp.br/sarajane/wp-content/uploads/2016/10/manual-latex-1.pdf>

Wikibooks, 2018. LaTeX/Document Structure. Disponível em: <https://en.wikibooks.org/wiki/LaTeX/Document_Structure#Global_structure>
