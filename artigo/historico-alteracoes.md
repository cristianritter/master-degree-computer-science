# Histórico de alterações do artigo

Registro das mudanças aplicadas no texto a partir dos comentários do orientador. Cada entrada
traz o comentário (copiado literalmente, porque o comentário original deixa de aparecer na
margem quando o trecho marcado sai do texto), o texto anterior e o texto novo. A discussão de
cada proposta está em `resposta-comentarios-orientador.md`.

---

## 1. Introdução: parágrafo de resultados

**Arquivo:** `sections/introduction.tex`, parágrafo que apresenta os resultados.
**Discussão:** item 6 de `resposta-comentarios-orientador.md`.

**Comentário do orientador** (jean.hauck, 2026-11-29), no trecho "found no association between code smell severity and test smell density":

> Sugiro inverter essa lógica de discurso para todos os lugares do artigo onde os resultados forem apresentados: primeiro falar sobre os pontos onde foram identificadas relações moderadas e só depois dizer que "não foram encontradas correlações estatisticamente significantes" etc. Para o leitor, essa inversão valoriza adequadamente todo o trabalho que você realizou. Para o leitor sempre vai parecer que foi fácil de fazer, se o resultado for simplesmente um "não há relação"

**Texto anterior:**

```latex
\textcolor{red}{As main results} found no association between code smell severity and test smell density; the data rule out a moderate or large one, though not a small one. A count of test smells, without
dividing by the size of the tests, does grow with severity, in the direction reported by
earlier studies; but part of this association reflects test size: it weakens when test
size is controlled, and disappears when the count is divided by it. No
individual test smell explains the absence of an association. Finally, linking each class
to every test that references it yields a precise null result, but about tests that, for
the most part, do not test the class.
```

**Texto novo:**

```latex
A count of test smells, without dividing by the size of the tests, grows with code smell
severity, in the direction reported by earlier studies. Part of this association, however,
reflects test size: it weakens when test size is controlled, and disappears when the count
is divided by it. Measured as density, test smells are not associated with severity; the
data rule out a moderate or large association, though not a small one, and no individual
test smell is associated either. Finally, linking each class to every test that references
it yields a precise null result, but about tests that, for the most part, do not test the
class.
```

---

## 2. Introdução: ordem das contribuições

**Arquivo:** `sections/introduction.tex`, lista de contribuições.
**Discussão:** item 6 de `resposta-comentarios-orientador.md` (mesma inversão: o achado sobre
tamanho e binding vem antes da conclusão de que a relação é no máximo pequena).

**Texto anterior:**

```latex
  \item Evidence that this relation is at most small: code smell severity cannot stand in
  for an assessment of the tests themselves.
  \item We show that the small association that raw counts suggest reflects, in part, the
  size of the tests, and that linking a class to every test that references it measures,
  for the most part, tests that exercise the class without testing it.
```

**Texto novo:**

```latex
  \item We show that the small association that raw counts suggest reflects, in part, the
  size of the tests, and that linking a class to every test that references it measures,
  for the most part, tests that exercise the class without testing it.
  \item Evidence that, once test size is accounted for, this relation is at most small:
  code smell severity cannot stand in for an assessment of the tests themselves.
```

---

## 3. Metodologia: pergunta principal e RQs

**Arquivo:** `sections/methodology.tex`, subseção *Research Questions* e, por consequência,
*Outcome Variables*, *Analysis* e uma frase do binding.
**Discussão:** itens 1 a 5 de `resposta-comentarios-orientador.md`.

**Comentários do orientador na metodologia:**

No trecho "We ask whether the production classes that professional developers perceive as smelly are…" (jean.hauck, 2026-11-16):

> A proposta é boa, mas me soa um pouco informal, dependendo do evento que você irá submeter. Sugiro uma abordagem mais tradicional: para a pergunta de pesquisa: "Our primary research question is: 'What is the relationship between test smells detected in test source code and the code smells present in the source code being tested?' The source code containing code smells comes from an existing dataset, while the test smells are detected using a static analysis tool."

No trecho "\item[RQ1] Is the perceived severity of code smells in a production class associated % wit…" (jean.hauck, 2026-11-16):

> Penso que devemos reduzir a complexidade do discurso no artigo, reduzindo essa questão da perceived severity, pois podemos considerar o dataset de code-smells como um ground-truth para a tua pesquisa. As limitações daquele dataset são definidas no escopo do paper que o descreve. Quem tiver curiosidade para saber as eventuais limitações daquele dataset pode obter no paper original

No trecho "\item[RQ1] Is the density of code smells perceived in application source code associated w…" (jean.hauck, 2026-11-16):

> Sugestão de redação

No trecho "\item[RQ2] Is any individual test smell, or any pair of code smell and test smell, associa…" (jean.hauck, 2026-11-16):

> Não entendi muito bem a diferença desta pergunta em relação à pergunta anterior

No trecho "\item[RQ3] How do the choices of outcome normalization and of test-to-code binding change…" (jean.hauck, 2026-11-16):

> Sugiro separar em duas RQs: "What is the impact of result normalization on the relationship between code smells and test smells?
>
> What is the impact of the test-to-code binding strategy on the relationship between code smells and test smells?"

No trecho "RQ2 checks whether a null aggregate result hides opposite effects of individual smells." (jean.hauck, 2026-11-16):

> Ainda não entendo muito bem a RQ2 em relação à RQ1. Essa análise já não estaria dentro da RQ1?

**Respostas do orientador às propostas** (comentários em `resposta-comentarios-orientador.md`):

- item 1 (pergunta principal): "Sugestão: "What are the relationships between the production code smells and the test smells of the tests dedicated to it?""
- item 3 (nova RQ1): "Excelente!"
- item 4 (juntar a RQ2 à RQ1): "Vale testar como ficaria desta forma no texto"
- item 5 (três RQs): "Ótimo!"
- resumo das mudanças: "Acho que a princípio é isso mesmo. Conversamos com calma na reunião"

**Texto anterior** (com as edições do orientador):

```latex
We ask whether the production classes that professional developers perceive as smelly are
tested by worse tests. We operationalize ``worse tests'' as test smells detected by a
static tool, and ``perceived as smelly'' as the severity that reviewers assigned to the
class in a curated code smell data set.

\begin{description}
  % \item[RQ1] Is the perceived severity of code smells in a production class associated
  % with the test smell density of the tests dedicated to that class?
  \item[RQ1] Is the density of code smells perceived in application source code associated with the density of test smells in the tests dedicated to that same source code?
  \item[RQ2] Is any individual test smell, or any pair of code smell and test smell,
  associated with perceived severity?
  \item[RQ3] How do the choices of outcome normalization and of test-to-code binding
  change the answer to RQ1?
\end{description}

RQ1 is the main question and is answered with three operationalizations
(Section~\ref{sec:analysis}). RQ2 checks whether a null aggregate result hides opposite
effects of individual smells. RQ3 makes explicit the two measurement decisions that, in
our data, decide whether an association appears at all.
```

**Texto novo:**

```latex
Our primary research question is: what are the relationships between the code smells of a
production class and the test smells of the tests dedicated to it? The code smells, with
their severity, come from an existing data set, MLCQ~\cite{madeyski2020mlcq}; the test
smells are detected with a static analysis tool, JNose~\cite{virginio2020jnose}.

\begin{description}
  \item[RQ1] Is the severity of the code smells of a production class associated with
  the density of test smells in the tests dedicated to it?
  \item[RQ2] What is the impact of outcome normalization on this relationship?
  \item[RQ3] What is the impact of the test-to-code binding strategy on this
  relationship?
\end{description}

RQ1 is the main question. We answer it for all test smells together, with three
operationalizations (Section~\ref{sec:analysis}), and for each test smell and each pair of
code smell and test smell, which shows whether an aggregate result hides opposite effects
of individual smells. RQ2 and RQ3 make explicit two measurement decisions: whether test
smells are divided by test size, which in our data decides whether a small association
appears, and which tests are linked to a class, which decides what is being measured.
```

**O que mudou, além do trecho acima:**

- A antiga RQ2 (análise por test smell e por par code smell × test smell) passou a fazer
  parte da RQ1, como o orientador sugeriu. A pergunta da RQ1 não menciona isso, para não
  ficar composta; a frase que explica as RQs anuncia a análise por smell.
- A antiga RQ3 foi dividida em RQ2 (normalização) e RQ3 (binding), com as redações
  aprovadas no item 5.
- Para a nova RQ2 não repetir o que a RQ1 já mostrava, a análise do tamanho dos testes saiu
  da RQ1 e foi para a RQ2. Na subseção *Analysis*:
  - **RQ1** agora tem a densidade (correlação de Spearman, confirmados × limpos,
    confirmados × disputados) e a análise por smell e por par;
  - **RQ2** tem as mesmas análises para os desfechos *raw* e *distinct*, o ajuste de
    Benjamini–Hochberg entre os três desfechos, a correlação parcial controlando o tamanho e
    a correlação do rótulo com o tamanho;
  - **RQ3** repete as análises da RQ1 e da RQ2 no ramo estendido, lidas junto com a
    precisão da auditoria.
- Em *Outcome Variables*, "RQ1 uses three outcomes" virou "We use three outcomes": a RQ1
  usa a densidade e a RQ2 compara as três.
- Referências às RQs atualizadas: "RQ2 and the sensitivity analyses" virou "the per-smell
  analysis of RQ1 and the sensitivity analyses"; "the deterministic branch answers RQ1"
  virou "answers RQ1 and RQ2"; "cells of RQ2" virou "cells of RQ1" no parágrafo de poder.
- "Perceived" saiu das RQs. O resto da redução de "perceived severity" (justificativa do
  rótulo contínuo, título) ainda será feito, como no item 2.
- Nenhum número nem análise mudou: só a organização entre as RQs.

---

## 4. Resultados: reorganizados pelas novas RQs

**Arquivo:** `sections/results.tex`, da subseção da RQ1 até o fim.
**Discussão:** itens 4 a 6 de `resposta-comentarios-orientador.md`; consequência da entrada 3.
Não havia comentários do orientador neste arquivo.

**Resumo:** o texto quase todo só mudou de lugar, por isso o registro é um mapa e não o texto
completo; o texto anterior está no histórico do Overleaf e no repositório. Nenhum número mudou.

| Nova subseção | Conteúdo | De onde veio |
|---|---|---|
| RQ1: Code Smell Severity and Test Smell Density | densidade, intervalo e equivalência | RQ1 antiga, 1º e 2º parágrafos |
| | confirmados × limpos (só densidade) e confirmados × disputados | RQ1 antiga, 4º parágrafo, sem a parte da contagem bruta |
| | robustez | RQ1 antiga, 5º parágrafo |
| | *Individual smells*: por smell e por par | RQ2 antiga, inteira |
| RQ2: Outcome Normalization | contagem bruta, papel do tamanho, correlação parcial, *distinct* | RQ1 antiga, 3º parágrafo |
| | confirmados × limpos na contagem bruta e conclusão sobre medir tamanho | RQ1 antiga, 4º parágrafo, e RQ3 antiga, *Normalization* |
| RQ3: Test-to-Code Binding | ramo estendido e auditoria | RQ3 antiga, *Binding*, sem mudança |

**Também mudou:**

- Saíram a frase de abertura da RQ3 antiga ("The two measurement decisions affect RQ1 in
  different ways…"), o "As shown in RQ1…" que repetia a análise de tamanho, e "perceived"
  em dois títulos e duas frases.
- As caixas de resposta foram reescritas para abrir pelo que se encontrou (item 6):

**Caixas anteriores:**

```latex
\rqanswer{RQ1}{We found no relation between the severity that reviewers perceived in a
production class and the density of test smells in its tests. The data rule out a relation
of moderate or large size, but not a small one. Counting test smells without dividing by
test size produces a relation, part of which comes from test size.}

\rqanswer{RQ2}{No individual test smell explains the absence of a relation in RQ1. We
found no smells with opposite effects that cancel out in the aggregate, at least none that
our tests could detect.}

\rqanswer{RQ3}{Both decisions matter, in different ways. Without dividing by test size, a
small relation appears that partly reflects test size. Linking classes to every test that references
them yields a precise null result, but about tests that, for the most part, do not test
the class.}
```

**Caixas novas:**

```latex
\rqanswer{RQ1}{Measured as density, test smells are not related to the severity of the
code smells of the class, neither in aggregate nor for any individual test smell or pair of
smells. The data rule out a relation of moderate or large size, but not a small one.}

\rqanswer{RQ2}{Counted without dividing by test size, test smells grow with severity, in
the direction reported by earlier studies. Part of this relation reflects test size: it
weakens when size is controlled and disappears in density.}

\rqanswer{RQ3}{Linking each class to every test that references it yields a precise null
result, but about tests that, for the most part, do not test the class.}
```

**Limite da inversão do item 6 nesta seção:** os resultados seguem a ordem das RQs, então a
seção ainda começa pela RQ1, que é o achado de densidade. A ordem das RQs foi mantida porque
a RQ1 é a pergunta principal; a inversão aparece no resumo, na introdução, na conclusão e nas
caixas de resposta.

---

## 5. Referências às RQs no resumo, na introdução, na conclusão e nos trabalhos relacionados

**Arquivos:** `main.tex` (conclusão), `sections/introduction.tex`, `sections/related.tex`.
**Discussão:** consequência das entradas 3 e 4. Nenhum comentário do orientador foi removido;
o comentário sobre o último parágrafo de *Test smells and production code* continua ancorado
e passou a incluir o texto novo.

**Conclusão (`main.tex`):** o tamanho dos testes passou a ser a RQ2 e a análise por smell
faz parte da RQ1.

```latex
% antes
disappears when test smells are divided by it (RQ3). Measured as density, test smells are
not related to severity (RQ1). The data rule out a moderate or large association, but not
a small one, and no individual test smell, nor any pair of code smell and test smell, is
associated with severity either (RQ2).
% depois
disappears when test smells are divided by it (RQ2). Measured as density, test smells are
not related to severity: the data rule out a moderate or large association, but not a
small one, and no individual test smell, nor any pair of code smell and test smell, is
associated with severity either (RQ1).
```

**Introdução:** a frase que resume as RQs.

```latex
% antes
\FreposDet{} repositories. RQ1 asks whether code smell severity is associated with test
smell density, RQ2 whether any individual test smell or pair of smells is, and RQ3 how the
normalization of the outcome and the binding affect the answer.
% depois
\FreposDet{} repositories. RQ1 asks whether code smell severity is associated with test
smell density, in aggregate and for individual test smells; RQ2 and RQ3 ask how the
normalization of the outcome and the binding, respectively, affect the answer.
```

**Trabalhos relacionados:** "measurement decisions that our RQ3 examines
(Section~\ref{sec:res-rq3})" virou "that our RQ2 and RQ3 examine (Sections~\ref{sec:res-rq2}
and~\ref{sec:res-rq3})".

O resumo não cita RQs por número e não mudou.

---

## 6. Menos ênfase em "perceived severity": título e justificativa do rótulo

**Arquivos:** `main.tex` (título), `sections/methodology.tex` (§III-B, *Code Smell Labels*).
**Discussão:** item 2 de `resposta-comentarios-orientador.md`.

**Comentário do orientador** (já registrado na entrada 3, no trecho da RQ1 antiga):

> Penso que devemos reduzir a complexidade do discurso no artigo, reduzindo essa questão da perceived severity, pois podemos considerar o dataset de code-smells como um ground-truth para a tua pesquisa. As limitações daquele dataset são definidas no escopo do paper que o descreve. Quem tiver curiosidade para saber as eventuais limitações daquele dataset pode obter no paper original

**Respostas do orientador ao item 2:** "Perfeito" (sobre manter, em versão curta, a
justificativa do rótulo contínuo) e "Excelente!" (sobre a proposta).

**Título:**

```latex
% antes
\title{Smelly Classes, Smelly Tests? Developer-Perceived Code Smells and Test Smell
Density in Dedicated Tests}
% depois
\title{Smelly Classes, Smelly Tests? Code Smell Severity and Test Smell Density in
Dedicated Tests}
```

**Rótulo agregado:** "i.e., the smell perceived as most severe" virou "i.e., the severity of
its most severe smell". Com isso, "perceived" não aparece mais no artigo.

**Justificativa do rótulo contínuo:** os dois parágrafos viraram um.

```latex
% antes
\paragraph{The sampling design makes binary labels circular}
MLCQ's appendix states that the reviewers of the last phase cross-checked only samples
already graded above none. We verified this in the data: all \FamostrasCrosscheck{}
cross-checked samples had a previous positive grade. The number of reviewers of a unit is
thus a consequence of its label, not independent evidence for it: \FpctUnidadesUmRevisor{}
of the units have a single reviewer, and almost all of them are negative. A rule such as
``positive if any reviewer graded above none'' discards the verdict of the cross-check,
which was collected precisely to judge the flagged samples: \FpctDisputadas{} of the
positive units with two or more reviewers were graded none by some reviewer.

The same design lets us measure how reliable an isolated ``none'' is. Because samples, and
not units, were routed to the cross-check, \FnoneRevisados{} units graded none were
reviewed again only because the other smell of the sample had been flagged. In
\FpctNoneSeSustenta{} of them the isolated ``none'' agreed with the final majority.
% depois
\paragraph{Why a continuous label}
MLCQ's appendix states that the reviewers of the last phase cross-checked only samples
already graded above none; in the data, all \FamostrasCrosscheck{} cross-checked samples
had a previous positive grade. The number of reviewers of a unit is thus a consequence of
its label: \FpctUnidadesUmRevisor{} of the units have a single reviewer, almost all of them
negative. A binary rule such as ``positive if any reviewer graded above none'' would
therefore be circular, and would discard the verdict of the cross-check: in
\FpctDisputadas{} of the positive units with two or more reviewers, some reviewer graded
none.
```

Saiu o parágrafo sobre a confiabilidade de um "none" isolado (quantas vezes um "none" de um só
revisor se manteve quando a amostra foi revisada de novo). Esses números não eram usados em
outro lugar do artigo e continuam na folha de fatos e no pacote de replicação. A palavra
"circular" foi mantida porque a seção de ameaças remete a ela.
