# Resposta aos comentários na metodologia

Professor, obrigado pelos comentários. Antes de mexer na metodologia, preferi juntar tudo
aqui: o que o senhor sugeriu, o que eu acho e uma proposta de meio-termo para cada ponto.
Nenhuma proposta muda os dados nem os resultados; muda a forma de apresentar.

Enquanto isso, subi as seções que ficaram prontas: **Introduction**, **Related Work** e
**Threats to Validity**. Sugiro lê-las antes desta resposta, principalmente a Introdução e
os Trabalhos Relacionados: elas explicam por que normalização e binding viraram perguntas
de pesquisa, e isso responde parte das dúvidas sobre as RQs. A metodologia ficou como o
senhor deixou, com a sua RQ1 e os comentários.

---

## 1. O parágrafo de abertura soa informal

**O que o senhor sugeriu:** uma pergunta principal explícita, no formato tradicional, e em
seguida a origem de cada lado (code smells de um dataset, test smells de uma ferramenta).

**O que eu acho:** concordo. "Tested by worse tests" e as aspas soam coloquiais, e o formato
que o senhor propõe é o que o revisor espera. Só ajustaria três detalhes da redação, para
ela descrever exatamente o que medimos:

- não medimos se o code smell está *presente*, e sim a *severidade* que o MLCQ atribui
  (de none a critical);
- os test smells são os dos testes *dedicados* à classe, não de qualquer teste;
- a unidade é a classe de produção.

**Proposta:**

> Our primary research question is: what is the relationship between the code smells of a
> production class and the test smells of the tests dedicated to it? The code smells, with
> their severity, come from an existing data set, MLCQ; the test smells are detected with a
> static analysis tool.

---

## 2. Reduzir a ênfase em "perceived severity" e tratar o dataset como ground truth

**O que o senhor sugeriu:** tratar o MLCQ como ground truth e deixar as limitações dele para
o artigo original.

**O que eu acho:** concordo com a simplificação. O "perceived" vinha sendo usado como
argumento, e isso complica o texto sem necessidade. Nas seções novas já troquei por
"severity" ou "severity graded by developers", sem mudar nenhuma afirmação.

Só há uma coisa que eu manteria, em versão curta: **por que usamos a severidade contínua (a
média dos revisores) em vez de um rótulo binário (tem/não tem o smell)**. Não é uma crítica
ao MLCQ. É a justificativa da nossa escolha de rótulo, e um revisor que conheça o dataset
pode perguntar por que não usamos um rótulo binário. Hoje isso ocupa dois parágrafos
na §III-B; proponho reduzir para três ou quatro frases.

**Proposta:**

- usar "severity" no texto todo, citando uma vez que ela foi atribuída por desenvolvedores
  profissionais (é uma característica do dataset, não um argumento nosso);
- encurtar a justificativa do rótulo contínuo, como descrito acima;
- tirar "Developer-Perceived" do título. Por exemplo: *Smelly Classes, Smelly Tests? Code
  Smell Severity and Test Smell Density in Dedicated Tests*.

---

## 3. A nova redação da RQ1

**O que o senhor sugeriu:**

> Is the density of code smells perceived in application source code associated with the
> density of test smells in the tests dedicated to that same source code?

**O que eu acho:** a estrutura está ótima, e eu a manteria. Só um termo não corresponde ao
que medimos: do lado da produção não há *densidade* de code smells. O que temos por classe é
a *severidade* atribuída no MLCQ. A densidade só existe do lado dos testes (ocorrências
divididas pelo tamanho do teste).

**Proposta:**

> RQ1: Is the severity of the code smells of a production class associated with the density
> of test smells in the tests dedicated to it?

---

## 4. A diferença entre a RQ2 e a RQ1

**O que o senhor perguntou:** qual é a diferença, e se essa análise já não estaria dentro da
RQ1.

**Explicação:** a RQ1 soma todos os test smells num número só por classe. A RQ2 olha cada test
smell separadamente (e cada par code smell × test smell). A ideia era verificar se o "nada"
do agregado não esconde efeitos opostos, como um smell que sobe com a severidade e outro que
desce, cancelando-se na soma. O resultado foi que não: nenhum smell isolado mostra associação.

**O que eu acho:** o senhor tem razão de que é parte da mesma pergunta. Ela só ganhou número
próprio porque é uma análise separada.

**Proposta:** juntar à RQ1, que passa a responder no agregado e por test smell. Isso libera
um número para a sugestão do item 5.

---

## 5. Separar a RQ3 em duas

**O que o senhor sugeriu:** uma RQ para o impacto da normalização e outra para o impacto da
estratégia de binding.

**O que eu acho:** concordo, e fica mais claro, porque as duas decisões pesam de jeitos
diferentes. A normalização decide se uma associação pequena aparece; o binding decide quais
testes estão sendo medidos.

**Proposta:** com a RQ2 incorporada à RQ1, as perguntas continuam sendo três:

> **RQ1:** Is the severity of the code smells of a production class associated with the
> density of test smells in the tests dedicated to it, in aggregate and for individual test
> smells?
>
> **RQ2:** What is the impact of outcome normalization on this relationship?
>
> **RQ3:** What is the impact of the test-to-code binding strategy on this relationship?

---

## O que muda no artigo se o senhor concordar

- **Metodologia:** o parágrafo de abertura (item 1), as RQs (itens 3 a 5), "severity" no
  lugar de "perceived severity" e a justificativa do rótulo encurtada (item 2).
- **Resultados:** a seção da RQ2 atual vira uma subseção da RQ1, e a RQ3 atual se divide em
  RQ2 (normalização) e RQ3 (binding). O conteúdo e os números são os mesmos, só reorganizados.
- **Introdução e título:** a frase que resume as RQs e o título.

Se o senhor preferir outro caminho em algum dos pontos, é só comentar aqui.

---

## 6. Ordem de apresentação dos resultados

**O que o senhor sugeriu** (comentário na introdução): inverter a lógica do discurso em todos
os lugares onde os resultados aparecem, falando primeiro dos pontos em que se identificaram
relações e só depois da ausência de correlação significativa, para que o resultado não pareça
um simples "não há relação".

**O que eu acho:** concordo com o objetivo. Abrir com "não encontramos associação" subestima
o trabalho, e o nosso resultado nulo vem acompanhado de achados que hoje aparecem depois dele.
Só não temos relações moderadas para colocar na frente: a única associação que aparece é a da
contagem bruta de test smells, que é pequena e reflete em parte o tamanho dos testes. Abrir
por ela, como achado principal, destacaria justamente o efeito de medida que o artigo mostra,
e o leitor encontraria o contrário nos resultados da RQ1.

**Proposta:** abrir com o que o estudo mostra, nesta ordem:

1. contados sem dividir pelo tamanho dos testes, os test smells crescem com a severidade, na
   mesma direção dos estudos anteriores;
2. essa associação vem em parte do tamanho dos testes: enfraquece quando o tamanho é
   controlado e desaparece na densidade (normalização, RQ2 na numeração do item 5);
3. ligar cada classe a todo teste que a referencia mede, na maior parte, testes que não a
   testam (binding, RQ3);
4. por isso a severidade dos code smells não substitui a avaliação dos próprios testes: a
   relação é no máximo pequena (RQ1).

Os números não mudam, só a ordem e a ênfase. Isso afeta o resumo, o parágrafo de resultados e
as contribuições da introdução, e a conclusão.
