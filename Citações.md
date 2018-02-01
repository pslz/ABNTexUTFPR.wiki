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

