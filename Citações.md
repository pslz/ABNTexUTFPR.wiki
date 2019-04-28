## Citação Indireta no final da frase

A citação indireta, geralmente é aquela que aparece no fim de uma sentença, sem a indicação explícita da autoria da frase.

* `\cite{Código da Referência}` - Exemplo de texto com citação indireta (SILVA; SOUZA, 2016).

## Citação Indireta com indicação de autoria

A citação Indireta com indicação de autoria explicitamente, mas não é uma cópia do texto da referência.

* `\citeonline{Código da Referência}` - Segundo Silva e Souza (2016), essa é uma citação indireta que deixa explícito a autoria da referência.

## Citação Direta Curta

A citação direta curta é aquela que utiliza as mesmas palavras da obra referenciada, mas possui menos de três linhas. Elas podem ser com ou sem indicação explícita de autoria, mas precisam indicar o número de página (quando houver)

```
``A filosofia da tecnologia, embora antiga como assunto de reflexão de alguns pensadores isolados''\cite[p. 11]{Cupani2016}.
```

Esse exemplo gera o seguinte texto: "A filosofia da tecnologia, embora antiga como assunto de reflexão de alguns pensadores isolados" (CUPANI, 2016, p. 11).

## Citação Direta Longa

Assim como a citação direta curta, a citação direta longa é a utilização das exatas palavras do texto de referência. A diferença da citação longa, é que o texto resultante tem mais de três linhas.

O código desse tipo de citação, tem a seguinte estrutura:
```
\begin{citacao}
Texto original \cite[p. NÚMERO DA PÁGINA (quando houver)]{Referência}.
\end{citacao}
```

A utilização do código acima, gera o seguinte resultado:

![Exemplo de utilização do comando de citação longa](https://i.imgur.com/ZzDiIXL.png)

## Citação de citação (Apud)

Para os casos em que você precisa referenciar um texto, que referencia diretamente uma outra pessoa, é preciso usar o recurso do **Apud**.

### Apud em citações indiretas no final da frase
Para citações indiretas nas quais colocamos a referência somente no final da frase, usamos o seguinte código:
```
\apud{referência que você está usando}{referencia citada pela sua referência}
```
O código acima resulta em textos como "... podem influenciar nas atividades em grupo (SILVA, 2015 apud MATOS, 1980)."


### Apud em citações indiretas com indicação de autoria

Para citações indiretas nas quais indicamos a autoria durante a construção da frase, usamos o seguinte código:
```
\apudonline{referência que você está usando}{referencia citada pela sua referência}
```
Esse código resulta em texto como "...segundo Silva (2015 apud MATOS, 1980)..."

**É importante destacar que o uso do comando do Apud requer que as **duas referências** estejam cadastradas no seu arquivo de referência. Deste modo, usando o exemplo anterior, no meu aquivo _.bib_ preciso incluir o registro da referência do trabalho de Silva (2015) e o de Matos (1980).**


## Links e Referências

[Sobre Apud](https://jufajardini.wordpress.com/2013/11/26/latex-citar-autores-citados-por-outro-autor-apud/)



