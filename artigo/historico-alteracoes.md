# Histórico de alterações do artigo

Registro das mudanças aplicadas no texto a partir dos comentários do orientador. Cada entrada
traz o comentário (copiado literalmente, porque o comentário original deixa de aparecer na
margem quando o trecho marcado sai do texto), o texto anterior e o texto novo. A discussão de
cada proposta está em `resposta-comentarios-orientador.md`.

## Pendências

Pontos que apareceram ao aplicar as mudanças e ainda não foram resolvidos. Cada um sai desta
lista quando vira uma entrada do histórico.

- **Background, smells mais frequentes:** a nota do orientador pede os smells mais frequentes nos
  catálogos; ficou de fora por falta de fonte lida sobre frequência. Incluir se ele indicar uma.
- **DOI do dataset (Zenodo ou Mendeley Data):** comentário do orientador na introdução. Depende
  da publicação do pacote de replicação; em submissão anônima, usar um link anonimizado.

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

---

## 7. Introdução: o problema e a pergunta principal

**Arquivo:** `sections/introduction.tex`, do segundo parágrafo até a frase que apresenta as RQs.
**Discussão:** o comentário sobre o "problema" pouco claro e as notas que o
orientador escreveu em vermelho no próprio texto da introdução.

**Comentário do orientador** em `resposta-comentarios-orientador.md`, no trecho "Introdução e
título":

> Deixei outras sugestões na introdução, especialmente em relação à estrutura argumentativa. Acho que ainda falta deixar um pouco mais claro o "problema"

**Notas do orientador no texto da introdução** (em vermelho, removidas do texto e copiadas aqui
literalmente):

> Acho muito cedo na introdução para já apresentar o que você fez, ou como fez. Me parece que para o leitor, ainda não está suficientemente claro qual é o problema decorrente dessa relação entre code-smells e test smells. Sugiro incluir aqui um parágrafo delineando claramente o problema dos code-smells e test smells e suas implicações conjuntas.

> Na sequência incluir um parágrafo que inicie com uma frase do tipo: "From this set of identified problems emerges the primary research question of this work: 'What are the relationships between the production code smells and the test smells of the tests dedicated to it?'. To answer this research question, we conducted an empirical study, beginning with (i) the selection of a dataset of production code smells; (ii) the creation of a dataset of test smells derived from it; (iii) the execution of...; followed by (iv)... [ir explicando brevemente a lista dos passos metodológicos que estão lá na seção de metodologia ...] "

**O que mudou:**

- **Problema (novo 2º parágrafo).** Atende à primeira nota: primeiro as implicações conjuntas
  (test smells enfraquecem os testes que protegem o código de produção, e código exercitado por
  testes com smells é mais propenso a defeitos, segundo Spadini et al.); depois por que a relação
  é difícil de medir (o tamanho dos testes e a ligação entre código e testes). O parágrafo não
  discute estudos específicos, que ficam para os trabalhos relacionados; a pergunta em aberto
  é se código problemático é testado por testes piores ou só por testes maiores. Isso motiva a
  RQ2 (normalização) e a RQ3 (binding).
- **Pergunta principal e passos (novo 3º parágrafo).** Segue o formato da segunda nota: "From
  these problems emerges the primary research question…", com a mesma redação da metodologia, e
  os passos (i) a (iv). As RQs passam a aparecer no passo (iv), e a frase separada que as
  apresentava saiu.
- **Saiu** a frase "The literature has been characterizing the production code side with metrics
  or with smells detected by a tool", que apresentava o MLCQ por contraste com as ferramentas de
  detecção. O MLCQ agora se justifica por si mesmo (a severidade graduada ajuda a decidir onde
  olhar primeiro) e pela novidade (nenhum estudo relacionou esses julgamentos aos testes).
- **Não mudou** o 1º parágrafo, com as edições do orientador ("production code", "recent studies"),
  nem os parágrafos de resultados e contribuições.

**Texto anterior** (com as edições e notas do orientador):

```latex
\textcolor{red}{The literature has been characterizing} the production code side with metrics or with smells detected by a
tool. 

We take the production side from a data set of developer judgments instead: is the
severity of the code smells of a production class related to the test smells of the tests
dedicated to it? MLCQ~\cite{madeyski2020mlcq} makes this question answerable. Its reviewers, \FrevisoresMlcq{} professional developers, graded the severity
of four code smells in open-source Java projects, from none to critical, at a recorded
commit. Unlike a binary label, a graded severity is information a team can use to decide
where to look first.

\textcolor{red}{Acho muito cedo na introdução para já apresentar o que você fez, ou como fez. Me parece que para o leitor, ainda não está suficientemente claro qual é o problema decorrente dessa relação entre code-smells e test smells. Sugiro incluir aqui um parágrafo delineando claramente o problema dos code-smells e test smells e suas implicações conjuntas.}

\textcolor{red}{Na sequência incluir um parágrafo que inicie com uma frase do tipo: "From this set of identified problems emerges the primary research question of this work: 'What are the relationships between the production code smells and the test smells of the tests dedicated to it?'. To answer this research question, we conducted an empirical study, beginning with (i) the selection of a dataset of production code smells; (ii) the creation of a dataset of test smells derived from it; (iii) the execution of...; followed by (iv)... [ir explicando brevemente a lista dos passos metodológicos que estão lá na seção de metodologia ...] " }

We collected the test smells of the MLCQ repositories at the commit the reviewers saw,
with JNose~\cite{virginio2020jnose}, and linked each annotated production class to the
tests dedicated to it, auditing the binding for whether the class is the target of the
test. Our primary outcome is test smell density, the number of occurrences divided by the
size of the tests. The resulting data set has \FarquivosDet{} production files from
\FreposDet{} repositories. RQ1 asks whether code smell severity is associated with test
smell density, in aggregate and for individual test smells; RQ2 and RQ3 ask how the
normalization of the outcome and the binding, respectively, affect the answer.
```

**Texto novo:**

```latex
The relation matters because the two sides compound each other. Test smells weaken the
tests that should protect production code: production code exercised by smelly tests is
more defect-prone~\cite{spadini2018testsmells}. If the code that most needs refactoring is
also the code with the weakest tests, refactoring it is riskier precisely where it is most
needed, and the smells on one side could help find problems on the other. Whether the
relation holds, however, is not settled, because two measurement choices can produce or
hide it. Larger tests have more room for test smells, and test smells do grow with test
size~\cite{martins2024diffusion}: if complex production code is tested by larger tests,
smelly code will seem to have smelly tests even when its tests are no worse for their size.
And a test may use a piece of code without testing it, so the way production code is
linked to tests decides which tests are measured. The studies above do not control for
test size, and it remains open whether problematic code is tested by worse tests or only by
larger ones.

From these problems emerges the primary research question of this work: what are the
relationships between the code smells of a production class and the test smells of the
tests dedicated to it? To answer it, we conducted an empirical study in four steps: (i) we
took the code smells, with their severity, from MLCQ~\cite{madeyski2020mlcq}, in which
\FrevisoresMlcq{} professional developers graded four code smells in open-source Java
projects, from none to critical, at a recorded commit; (ii) we collected the test smells
of the MLCQ repositories at the commit the reviewers saw, with
JNose~\cite{virginio2020jnose}; (iii) we linked each graded class only to the tests
dedicated to it, auditing whether the class is the target of the test; and (iv) we related
severity to test smell density (RQ1) and examined how the normalization of the outcome
(RQ2) and the binding (RQ3) affect the answer. Unlike a binary label, a graded severity is
information a team can use to decide where to look first, and, to our knowledge, no study
has related such judgments to the tests of the judged code. The resulting data set has
\FarquivosDet{} production files from \FreposDet{} repositories.
```

---

## 8. Trabalhos relacionados: ordem das subseções

**Arquivo:** `sections/related.tex`.
**Origem:** edição direta do orientador no Overleaf, em 2026-11-29, sem nota nem comentário.

**O que mudou:** as duas subseções de contexto passaram para antes dos estudos mais próximos.

| Antes | Depois |
|---|---|
| 1. Test smells and production code | 1. Developer judgments of code smells |
| 2. Developer judgments of code smells | 2. Test smell detection and test-to-code binding |
| 3. Test smell detection and test-to-code binding | 3. Test smells and production code |

**Por que foi adotada:** a seção passa a ir do geral para o específico, e os estudos mais
próximos (Tahir, Tufano, Cai) ficam no fim, logo antes do parágrafo de síntese que o orientador
pediu ("Based on an analysis of related work…"). No Overleaf a ordem já era esta; no
repositório as subseções foram movidas sem mudar o texto. A ordem só fica completa com o
parágrafo de abertura e o parágrafo final da seção, que são os próximos passos.

---

## 9. Trabalhos relacionados: parágrafo de abertura

**Arquivo:** `sections/related.tex`, logo após o título da seção.

**Pedido do orientador (resumo):** a seção começava direto numa subseção. Ele escreveu um
parágrafo de abertura que situa o tema, afirma que poucos estudos relacionam a qualidade do
código de produção à do código de teste e anuncia o que vem a seguir, e comentou no "..." do
texto: "Listar os tópicos das subseções".

**Texto do orientador** (em vermelho no Overleaf, removido do texto):

```latex
\textcolor{red}{The quality of software source code, in its various dimensions, has been a constant concern within the software engineering research community, attracting significant scholarly attention. However, the investigation into potential relationships between the quality of production source code and the quality of test code is the subject of a limited number of studies. In the following, recent work on ... is presented. }
```

**Nossa proposta:** manter a função e a estrutura do parágrafo dele (tema, lacuna, roteiro),
com quatro ajustes de redação.

**Motivos dos ajustes:**

- "recent work" não é exato: parte dos trabalhos discutidos é de 2016 ou anterior;
- "attracting significant scholarly attention" é uma afirmação genérica sem citação, do tipo que
  revisores marcam como enchimento; a ideia foi mantida de forma mais curta;
- "production source code" virou "production code", conforme os comentários do orientador sobre
  terminologia;
- o "..." foi completado com as três subseções, na ordem nova, como o comentário pediu.

**Texto novo:**

```latex
The quality of source code, in its various dimensions, has long been a concern of software
engineering research. The relationship between the quality of production code and the
quality of the test code that exercises it, however, has been the subject of a limited
number of studies. In the following, we discuss work on three topics: data sets of
developer judgments of code smells, test smell detection and the binding between tests and
production code, and the studies that relate test smells to production code.
```

**Mudanças:** no Overleaf, o parágrafo em vermelho foi substituído pelo texto novo e o comentário
sobre o "..." deixou de aparecer na margem; no repositório, o parágrafo foi inserido no mesmo
lugar. O "limited number of studies" foi mantido; a introdução e a subseção dos estudos mais
próximos ainda dizem "Several studies", o que foi anotado nas pendências.

---

## 10. Trabalhos relacionados: parágrafo do Tahir

**Arquivo:** `sections/related.tex`, subseção *Test smells and production code*.

**Pedido do orientador (resumo):** deixar explícitas as principais diferenças entre o estudo do
Tahir e o nosso, e evitar "production class". Comentários no parágrafo:

- em "production classes": "Eu prefiro evitar a terminologia "production class". Acho que seria melhor referir sempre como "production code", para deixar uma visão um pouco mais genérica e não somente focado em programação orientada a objetos, pois parece limitar muito o escopo da pesquisa"
- na frase final ("The number of test smell types is one of our outcomes…"): "E quais as principais diferenças entre esse estudo e o seu?"

Em outro comentário da subseção, ele pediu o estilo de apresentar primeiro o que o estudo fez e
deixar a diferença explícita na última frase do parágrafo.

**Texto anterior** (com as edições do orientador):

```latex
Tahir et al.~\cite{tahir2016classfeatures} correlate metrics of production classes with
the number of test smell types in their unit tests, and find that complexity metrics, such
as cyclomatic complexity and weighted methods per class, are strong indicators of smelly
tests. They interpret the association as a consequence of the size and complexity of the
class, and do not control for the size of the tests, although test smells grow with it.
Using the same detector as our study/, Martins et al.~\cite{martins2024diffusion} find that
most test smells correlate with the size, complexity, and coupling of the test code. The
number of test smell types is one of our outcomes; we report it alongside density and with
the effect of test size removed (Section~\ref{sec:res-rq1}).
```

**Nossa proposta:** reescrever o parágrafo nesse estilo: o que o estudo fez, o que encontrou e,
na última frase, a diferença para o nosso.

**Motivos:**

- a última frase falava de um desfecho nosso, não da diferença; agora diz que diferimos no lado da
  produção (severidade julgada por desenvolvedores, não métricas de classe) e no desfecho
  (densidade e número de tipos de test smells com o efeito do tamanho removido);
- a descrição da explicação do Tahir estava imprecisa: pela fonte, ele propõe o tamanho *do teste*
  como uma das explicações ("may"), não só o tamanho da classe; o texto diz "among the
  explanations the authors offer";
- a frase sobre o Martins et al. saiu do meio do parágrafo, que ficava narrando outro estudo (o
  problema que o orientador apontou no último parágrafo da subseção); ficou só a citação, como
  fonte de que test smells crescem com o tamanho do teste;
- a referência foi atualizada para a RQ2, onde agora está o número de tipos de test smells;
- os resultados para LCOM e DIT saíram, por não servirem à comparação;
- o binding não foi apresentado como diferença: Tahir usa convenção de nomes e static call graph
  aplicados manualmente, e a fonte não diz como combina os dois.

**Sobre "production classes":** mantido neste parágrafo, porque a unidade do estudo do Tahir é a
classe ("production class–unit test pairs"). O comentário continua coberto pela pendência de
terminologia.

**Texto novo:**

```latex
Tahir et al.~\cite{tahir2016classfeatures} link production classes to their unit tests by
naming convention and static call graph, and correlate metrics of the classes with the
number of test smell types in the tests. Complexity metrics, such as cyclomatic complexity
and weighted methods per class, are strong indicators of smelly tests. Among the
explanations the authors offer is the size of the tests: a complex class may be tested by a
large unit test, which has more chances of containing test smells. They do not control for
test size, however, although test smells grow with it~\cite{martins2024diffusion}, so the
association does not separate smellier tests from larger ones. Our study differs in the
production side, the severity of code smells graded by developers instead of class metrics,
and in the outcome: we divide test smells by the size of the tests, and report the number
of test smell types with the effect of test size removed (Section~\ref{sec:res-rq2}).
```

**Mudanças:** parágrafo substituído no Overleaf e no repositório; os dois comentários do
orientador neste parágrafo deixaram de aparecer na margem. Saíram das pendências os dois itens
sobre o parágrafo do Tahir.

---

## 11. Trabalhos relacionados: parágrafo do Tufano

**Arquivo:** `sections/related.tex`, subseção *Test smells and production code*.

**Pedido do orientador (resumo):** explicar o que é o DECOR e deixar explícita a limitação da
abordagem do Tufano e que ela é a principal diferença para o nosso trabalho. Comentários no
parágrafo:

- em "DECOR": "O que é DECOR?"
- em "class": "code fragments"? (ele mesmo aplicou a troca no texto)
- na frase final ("ours keeps only the tests dedicated to a class…"): "Deixar mais explícita a limitação da abordagem daquele estudo e que esta é a principal diferença deste trabalho"

**Texto anterior** (com as edições do orientador):

```latex
Tufano et al.~\cite{tufano2016nature} mine association rules between the test smells of a
test class and the code smells, detected by DECOR, of production class with which
the test has a structural dependency. Authors find that Eager Test and Assertion Roulette
co-occur with smells of large and complex classes, such as Blob and Spaghetti Code, and
explain it by the effort of testing such classes. Their binding between production code and test code includes code fragments that a
test uses without testing them; ours keeps only the tests dedicated to a class
(Section~\ref{sec:binding}).
```

**Nossa proposta:** o que o estudo fez (regras de associação, DECOR, binding por qualquer
dependência estrutural), o que encontrou e como os autores explicam e, no fim, a limitação e a
diferença, com a frase "This is the main difference to our study".

**Motivos:**

- DECOR explicado em meia frase a partir do próprio texto do Tufano ("identifies smells using
  detection rules rooted in internal quality metrics"), sem referência nova;
- a limitação ficou explícita: como qualquer dependência estrutural conta ("All production classes
  having structural dependencies (e.g., method invocations) with a test class are considered as
  exercised"), os smells de um teste são atribuídos também a classes que ele só usa; a frase
  seguinte diz que essa é a principal diferença e aponta a RQ3, que testa essa escolha;
- a explicação dos autores foi detalhada conforme a fonte (testes de classes complexas exercitam
  vários métodos e precisam de mais asserções);
- "code fragments" voltou a ser "classes": a unidade do estudo do Tufano é a classe, e "code
  fragments" sugeriria trechos de código; mesmo critério do parágrafo do Tahir, e a questão geral
  continua na pendência de terminologia;
- corrigidos "of production class with which" (sem artigo) e "Authors find" (sem "The");
- a diferença no lado da produção (smells julgados × detectados) não entrou, para manter o
  parágrafo focado na diferença principal; como vale para os três estudos, foi anotada nas
  pendências para o parágrafo de síntese.

**Texto novo:**

```latex
Tufano et al.~\cite{tufano2016nature} mine association rules between the test smells of a
test class and the code smells of the production classes it exercises. The code smells are
detected by DECOR, a detector that applies rules on internal quality metrics of the class,
and a production class counts as exercised when the test class has any structural
dependency on it, such as a method invocation. The authors find that Eager Test and
Assertion Roulette co-occur with smells of large and complex classes, such as Blob and
Spaghetti Code, and explain it by the effort of testing such classes: a test of a complex
class tends to exercise several of its methods and to need more assertions. Because any
dependency counts, however, the smells of a test are also attributed to classes that the
test only uses, without testing them. This is the main difference to our study, which keeps
only the tests dedicated to a class (Section~\ref{sec:binding}) and examines how the
binding changes the relation (Section~\ref{sec:res-rq3}).
```

**Mudanças:** parágrafo substituído no Overleaf e no repositório; os comentários do orientador
neste parágrafo deixaram de aparecer na margem. Nova pendência sobre o parágrafo de síntese.

---

## 12. Trabalhos relacionados: parágrafo do Cai

**Arquivo:** `sections/related.tex`, subseção *Test smells and production code*.

**Pedido do orientador (resumo):** apresentar primeiro o que o estudo fez e deixar a diferença
na frase final; usar os termos do nosso trabalho, e não "implementation smells"; deixar claro
qual é a principal diferença, perguntando se ela é só quais smells foram analisados. Ele também
editou o texto em vermelho ("the question of test smells and production code" e "authors").
Comentários no parágrafo:

- em "as we do": "Uma sugestão importante de estilo: Para o leitor, é melhor sempre primeiro apresentar o que o estudo fez e na frase final do parágrafo deixar explícita a diferença para este trabalho. Ficar colocando pequenas comparações ao longo do texto pode passar despercebido para o leitor ou minimizar as diferenças daquele estudo para o teu trabalho"
- em "implementation smells": "Tomar cuidado com a nomenclatura. Aqui está chamando de "implementation smells". Mesmo que essa seja a forma que aqueles autores nomeiam, seno teu trabalho você for chamar de "production code smells", deve sempre utilizar esses mesmos termos"
- em "Our production side covers different smells": "Deixar sempre mais claro que esta é a principais diferença. Para este trabalho específico, a maior diferença é somente quais smells foram analisados?"

**Texto anterior** (com as edições do orientador):

```latex
Cai~\cite{cai2026paired} is the most recent study of the question of \textcolor{red}{test smells and production code}. Mining the history of
long-lived Java repositories, in classes linked by naming convention and audited as we do,
\textcolor{red}{authors} relates test smells to implementation smells detected by DesigniteJava, such as Long
Statement and Magic Number. The most prevalent rules have modest lift, which \textcolor{red}{authors}
attributes to the ubiquity of these smells rather than to a strong dependence; the
strongest rules hold only in a few repositories. Our production side covers different
smells, judged rather than detected: Blob, Data Class, Feature Envy, and Long Method, as
graded by the MLCQ reviewers and aggregated per production class.
```

**Nossa proposta:** o que o estudo fez (repositórios, binding, regras de associação,
DesigniteJava), o que encontrou e, na última frase, a diferença principal. Resposta à pergunta:
não é só quais smells; a diferença está no que é relacionado, em três dimensões: quais smells
(de classe, não de método), como são medidos (severidade julgada por revisores, não presença
detectada por ferramenta) e o desfecho (densidade de test smells, não presença de tipos).

**Motivos:**

- conferido na fonte: o DesigniteJava detecta os dois lados; os code smells são "fine-grained",
  "primarily at the method level", agregados por classe; o binding é por naming convention, com
  validação manual de uma amostra de links; as regras relacionam a presença de tipos de smells;
- o "as we do" saiu do meio do texto; a semelhança do binding foi para a última frase, onde
  explica por que a diferença principal está no que é relacionado;
- "implementation smells" virou "code smells", qualificados como "fine-grained, mostly at the
  method level";
- o artigo tem um único autor (Ziwen Cai): "authors" virou "the author"; a ideia de "test smells
  and production code" entrou como "relating test smells to production code";
- o número de repositórios (19) foi incluído, por dar a escala do estudo. É dado do trabalho
  citado, não do nosso; por isso o trecho "19 long-lived" foi liberado na lista `PERMITIDOS` do
  conferidor (`tools/folha_de_fatos.py`), com o motivo.

**Texto novo:**

```latex
Cai~\cite{cai2026paired} is the most recent study relating test smells to production code.
Mining the history of 19 long-lived Java repositories, the author links test classes to
production classes by naming convention, validates a sample of the links manually, and
mines association rules between the test smells of a test class and the code smells of the
linked production class, both detected by DesigniteJava. The code smells are fine-grained,
mostly at the method level, such as Long Statement and Magic Number, and are aggregated per
class. The most prevalent rules have modest lift, which the author attributes to the
ubiquity of these smells rather than to a strong dependence, and the strongest rules hold
only in a few repositories. The binding is close to ours, so the main difference lies in
what is related: Cai relates the presence of detected smell types, whereas we relate the
severity of class-level code smells (Blob, Data Class, Feature Envy, and Long Method), as
graded by the MLCQ reviewers, to the density of test smells in the dedicated tests.
```

**Mudanças:** parágrafo substituído no Overleaf e no repositório; os comentários do orientador
neste parágrafo deixaram de aparecer na margem. A pendência sobre o parágrafo de síntese continua:
lá a diferença "julgados × detectados" deve ser tratada para os três estudos juntos.

---

## 13. Trabalhos relacionados: parágrafo final

**Arquivo:** `sections/related.tex`, fim da seção e abertura da subseção *Test smells and
production code*.

**Pedido do orientador (resumo):** terminar com uma discussão das limitações e diferenças dos
estudos, mas o último parágrafo estava confuso: parecia uma conclusão e acabava incluindo outro
estudo (Spadini). Em nota no texto, pediu um parágrafo final no formato clássico ("Based on an
analysis of related work…"). Comentário no parágrafo:

- "Acho bem legal terminar cada subseção com uma breve discussão das limitações e diferenças dos outros estudos para o teu. Mas, ficou um pouco confuso este último parágrafo. Parece fazer uma conclusão da subseção, mas acaba incluindo outro estudo que parece ser mais um trabalho relacionado ao final."

**Texto anterior** (parágrafo com as edições do orientador e a nota dele em vermelho):

```latex
In these studies, the reported associations involve detected smells tied to size and
complexity, and none of them controls for the size of the tests. Such a control of the size of the tests has
precedent in the study of test smells, as Spadini et al.~\cite{spadini2018testsmells} find
that production code exercised by smelly tests is more defect-prone, also when the
size of the tests is controlled. The control for test size and the binding are the two
measurement decisions that our RQ2 and RQ3 examine (Sections~\ref{sec:res-rq2}
and~\ref{sec:res-rq3}).

\textcolor{red}{Incluir aqui um parágrafo final discutindo os demais trabalhos em geral. Sugiro incluir algo no formato clássico: "Based on an analysis of related work, it can be observed that most studies address ..., while others focus on ... . However, despite the importance of potential relationships between code smells in production code and those in test code, few studies directly address these connections. The limited research that does explore this topic is restricted to ..., whereas this work specifically examines ... and offers the following contributions: ... . ..."}
```

**Nossa proposta:** um único parágrafo no formato da nota: o que a maioria dos trabalhos faz, o
que poucos fazem, as limitações desses poucos e o que este trabalho faz.

**Motivos:**

- o Spadini ficou só como citação ("such a control has precedent"), como o Martins no parágrafo
  do Tahir, e deixou de parecer mais um trabalho relacionado no fim;
- a generalização "detected smells tied to size and complexity" saiu, por não valer para o Cai; a
  limitação passou a ser como o lado da produção é medido (métricas no Tahir, DECOR no Tufano,
  DesigniteJava no Cai), o que vale para os três;
- "no reported control" em vez de "none controls": o Tahir diz explicitamente que não controla, e
  os outros dois não mencionam controle algum;
- o binding como limitação comum: nenhum dos três compara estratégias de binding;
- a lista de contribuições pedida no fim do modelo não foi repetida, porque já está no fim da
  introdução; a última frase diz o que o trabalho examina e liga às RQs.

**Mudança auxiliar:** a abertura da subseção dizia "Several studies relate test smells to the
production code their tests exercise. We discuss the closest ones in turn." e passou a "A few studies relate test smells to the production code their tests exercise; we discuss them in turn.",
para não contradizer o "limited number of studies" da abertura da seção e o "Few studies" da
síntese.

**Texto novo:**

```latex
Based on this analysis of related work, data sets of developer judgments of code smells
have been used mainly as ground truth for detection, and work on test smells has provided
detectors and strategies to link tests to the production code they test. Few studies,
however, directly relate the test smells of a test to the code smells of the production code
it exercises, and the limited research that does is restricted in three ways: the production
side is measured by metrics or by smells detected by a tool, not by developer judgments; the
outcome is the presence or number of test smells, with no reported control for the size of
the tests, although such a control has precedent~\cite{spadini2018testsmells}; and none of
these studies examines how the choice of binding affects the association. This work relates
the severity of code smells, as graded by developers, to the density of test smells in the
tests dedicated to each class, and examines the two measurement decisions that the previous
studies leave open: the normalization of the outcome (RQ2) and the binding between tests and
production code (RQ3).
```

**Mudanças:** parágrafo e nota substituídos no Overleaf; no repositório, o parágrafo substituído
(a nota só existia no Overleaf). O comentário do orientador no parágrafo deixou de aparecer na
margem. Saíram das pendências a generalização "tied to size and complexity" e a do parágrafo de
síntese; a de "Several studies" ficou restrita à introdução.

---

## 14. Trabalhos relacionados: subseção *Developer judgments of code smells*

**Arquivo:** `sections/related.tex`, subseção *Developer judgments of code smells*.

**Pedido do orientador (resumo):** afirmar a lacuna com "to the best of our knowledge" (edição
direta em vermelho) e trocar "classes" por um termo de código de produção. Comentário:

- em "classes": "production source-code"?

**Texto anterior** (com a edição do orientador):

```latex
Data sets of developer judgments, such as MLCQ~\cite{madeyski2020mlcq}, are used mainly as
ground truth for detection: ImprovMLCQ~\cite{carneiro2025improvmlcq}, for instance,
enriches MLCQ with features extracted by metrics and code smell detection tools to
evaluate machine learning detectors. \textcolor{red}{To the best of our knowledge, we were unable to find studies that} relate Developer judgments to the test smells of
the tests of the judged classes.
```

**Nossa proposta:** manter o "to the best of our knowledge" dele, trocar "judged classes" por
"judged code" e acrescentar uma frase final com a diferença para o nosso estudo.

**Motivos:**

- "to the best of our knowledge" junto com "we were unable to find" ficava redundante, e
  "Developer" estava com maiúscula no meio da frase;
- o MLCQ julga amostras que são classes (Blob, Data Class) ou métodos (Feature Envy, Long
  Method), então "judged classes" era impreciso; "judged code" é fiel ao MLCQ e atende ao
  comentário;
- a subseção terminava na lacuna; a frase final diz a diferença, no estilo pedido para as outras
  subseções (o que os trabalhos fazem e, no fim, a diferença para o nosso).

**Texto novo:**

```latex
Data sets of developer judgments, such as MLCQ~\cite{madeyski2020mlcq}, are used mainly as
ground truth for detection: ImprovMLCQ~\cite{carneiro2025improvmlcq}, for instance,
enriches MLCQ with features extracted by metrics and code smell detection tools to
evaluate machine learning detectors. To the best of our knowledge, no study relates these
judgments to the test smells of the tests that exercise the judged code. Our study uses the
MLCQ judgments not as ground truth for detection, but as the production side of that
relation.
```

**Mudanças:** parágrafo substituído no Overleaf e no repositório; o comentário do orientador em
"classes" deixou de aparecer na margem.

---

## 15. Introdução: 1º parágrafo e critério de terminologia

**Arquivo:** `sections/introduction.tex`, 1º parágrafo.

**Pedido do orientador (resumo):** evitar "classes", para o trabalho não parecer restrito à
orientação a objetos. Ele editou o parágrafo direto no Overleaf ("usually", "production code",
"recent studies have supported expectation"), e as edições não estavam no repositório.
Comentário:

- em "%classes%": "Acho melhor evitar focar somente em "classes", pois isso parece limitar o alcance e o impacto da proposta do trabalho a somente o paradigma orientado a objetos. Claro que os code-smells sempre tendem para a POO, mas os seus princípios basilares são mais amplos. Algum revisor pode reduzir a avaliação do artigo por achar que somente foca exclusivamente em POO"

O outro comentário do parágrafo, em "Production code and test code" (definir os dois termos com
referências), continua aberto: está nas pendências, porque precisa de fonte.

**Texto anterior** (Overleaf, com as edições do orientador):

```latex
Production code and test code usually evolve together, and both accumulate smells: symptoms of
design and implementation choices that make code harder to understand and
maintain~\cite{vandeursen2001refactoring}. A natural expectation is that problematic \textcolor{red}{production code} %classes%
is tested by problematic tests. \textcolor{red}{recent} studies
\textcolor{red}{have supported expectation}, reporting associations between test smells and the complexity of the
production \textcolor{red}{code}~\cite{tahir2016classfeatures} or the code smells detected in
it~\cite{tufano2016nature,cai2026paired}. If the expectation holds, quality tools could
link findings on both sides and guide their joint refactoring~\cite{cai2026paired}.
```

**Nossa proposta:** aceitar "usually" e "production code"; trocar "recent studies have
supported expectation" por "A few studies support this expectation".

**Motivos:**

- "production code" é o termo certo na motivação, que é um argumento geral;
- "usually" deixa a primeira afirmação mais cautelosa;
- "recent" não é exato (Tahir e Tufano são de 2016), faltava "this" e "recent" estava com
  minúscula no início da frase;
- "A few" harmoniza com os trabalhos relacionados, que agora dizem "limited number of studies"
  e "Few studies";
- o início "Production code and test code" ficou intocado, para o comentário sobre a definição
  continuar na margem; a marcação "%classes%" saiu, e com ela o comentário ancorado nela.

**Critério de terminologia para o artigo todo:**

- **"production code"** onde o argumento é geral: motivação, síntese dos trabalhos
  relacionados, implicações e conclusão;
- **"class"** onde é fato da medição: na nossa unidade de análise (os julgamentos do MLCQ são
  agregados por classe e o binding liga testes a classes) e na descrição de estudos cuja unidade
  é a classe (Tahir, Tufano, Cai);
- uma frase nas ameaças à validade: o estudo mede por classe porque os projetos são Java, mas
  os conceitos de code smell e test smell não dependem do paradigma.

**Texto novo:**

```latex
Production code and test code usually evolve together, and both accumulate smells: symptoms
of design and implementation choices that make code harder to understand and
maintain~\cite{vandeursen2001refactoring}. A natural expectation is that problematic
production code is tested by problematic tests. A few studies support this expectation,
reporting associations between test smells and the complexity of the production
code~\cite{tahir2016classfeatures} or the code smells detected in
it~\cite{tufano2016nature,cai2026paired}. If the expectation holds, quality tools could
link findings on both sides and guide their joint refactoring~\cite{cai2026paired}.
```

**Mudanças:** parágrafo substituído no Overleaf e no repositório, que voltam a ter o mesmo texto
neste trecho. Saíram das pendências o 1º parágrafo da introdução e o "Several studies"; a de
terminologia passou a ser a aplicação do critério no resto do artigo.

---

## 16. Terminologia: aplicação do critério no artigo

**Arquivos:** `main.tex` (título, resumo, conclusão), `sections/related.tex`,
`sections/threats.tex`.

**Pedido do orientador (resumo):** evitar "class"/"classes", para o trabalho não parecer
restrito à orientação a objetos (comentários na introdução e nos trabalhos relacionados,
registrados nas entradas 10, 14 e 15).

**Nossa proposta:** aplicar o critério da entrada 15 a todas as ocorrências de "class"/"classes"
do artigo (cerca de 110), agrupadas assim:

- **termos técnicos, mantidos:** "test class" (o arquivo JUnit), "Data Class" (nome do smell),
  "weighted methods per class" (nome da métrica), "nested class" (defeito do detector),
  "top-level class", "class declaration", "class member" (denominador da densidade);
- **estudos citados cuja unidade é a classe, mantidos:** Tahir, Tufano, Cai;
- **nossa unidade de análise, mantida:** metodologia, resultados, passos do método e
  contribuições na introdução, resultados no resumo e na conclusão, ameaças à validade;
- **pergunta principal e RQ1, mantidas:** "the code smells of a production class" define o que
  é medido; trocar deixaria a pergunta vaga;
- **argumento geral, trocado:** as quatro ocorrências abaixo, mais uma frase nova nas ameaças à
  validade.

**Mudanças:**

| Onde | Antes | Depois |
|---|---|---|
| Título | Smelly Classes, Smelly Tests? … | Smelly Code, Smelly Tests? … |
| Resumo, 1ª frase | Several studies report … of the production class under test, which suggests that problematic classes are tested by problematic tests. | A few studies report … of the production code under test, which suggests that problematic production code is tested by problematic tests. |
| Conclusão, implicações | the severity of the code smells of a class does not indicate the quality of its tests | the severity of the code smells of production code does not indicate the quality of the tests that exercise it |
| Trabalhos relacionados | Linking a test to the class it tests is a problem of its own. | Linking a test to the unit it tests is a problem of its own. |
| Ameaças, validade externa | (nova frase) | We study Java projects, so the unit of analysis is the class; the measurement design, however, does not depend on the paradigm and can be applied to other units of production code. |

**Motivos:**

- título e resumo são o que o revisor lê primeiro, e é onde a preocupação do orientador pesa
  mais; "Smelly Code, Smelly Tests?" mantém o paralelismo do título anterior;
- no resumo, "Several" virou "A few", como na introdução e nos trabalhos relacionados;
- a implicação para praticantes é argumento geral;
- "unit" é o termo do próprio Van Rompaey e Demeyer ("units under test");
- a frase nas ameaças responde ao revisor que o orientador antecipou; ela afirma só o que é
  verificável no nosso desenho ("the measurement design does not depend on the paradigm"), e não
  uma tese geral sobre code smells, que exigiria fonte.

Com isso a pendência de terminologia sai da lista.

---

## 17. Introdução: definição de *production code* e *test code*

**Arquivos:** `sections/introduction.tex` (1º parágrafo) e `refs.bib`.

**Pedido do orientador:** comentário em "Production code and test code":

- "Incluir uma breve conceituação de "produtcion code" e "test code", logo após a primeira frase. Poderia ser algo como: "We define production code as ... and test code as ... " citando uma ou duas referências que apoiem os conceitos"

**Nossa proposta:** uma frase logo após a primeira, com a definição de Meszaros, *xUnit Test
Patterns: Refactoring Test Code* (Addison-Wesley, 2007).

**Busca da fonte:**

- Zaidman et al. (ICST 2008) e o relatório técnico de Lubsen, Zaidman e Pinzger (2009) não
  definem os termos; a distinção deles é só operacional ("To separate production classes from
  test classes we use regular expressions to detect JUnit test case classes");
- o glossário de Meszaros define os dois, como lido no site do livro mantido pelo autor
  (xunitpatterns.com, "Copyright 2003-2008 Gerard Meszaros"):
  - *test code*: "Code written specifically to test other code whether that code is production
    code or other test code.";
  - *production code*: o termo foi escolhido para distinguir o código de teste "from the code that
    we are testing", e designa "the code that we are writing, whether to ship in a product or
    deploy into production".

**Motivos:**

- uma única referência basta: ela define os dois termos explicitamente;
- a definição não depende de classes, o que também atende à preocupação do orientador com a
  orientação a objetos;
- a citação é do livro, que é o que se cita academicamente; a redação foi conferida no glossário
  do site do livro, não no exemplar impresso.

**Texto novo** (frase inserida depois da primeira frase da introdução):

```latex
Following Meszaros~\cite{meszaros2007xunit}, we call test code the code written specifically
to test other code, and production code the code being tested, whether it ships in a product
or is deployed into production.
```

**Mudanças:** frase inserida no Overleaf e no repositório, e a referência acrescentada ao
`refs.bib`. O trecho comentado ("Production code and test code") não foi alterado, então o
comentário continua na margem, já atendido. A pendência da definição sai da lista.

---

## 18. Seção de Background

**Arquivos:** `sections/related.tex` (nova seção antes de Related Work), `refs.bib`,
`tools/folha_de_fatos.py`.

**Pedido do orientador** (nota em vermelho antes dos trabalhos relacionados, removida do texto):

```latex
\textcolor{red}{IMPORTANTE: Senti falta de uma seção de Backgound de meia página, apresentando os principais conceitos da literatura sobre code-smells e test smells, quais as diferenças e similaridades quais os principais catálogos de smells e quais os mais frequentes nesses catálogos}
```

**Nossa proposta:** uma seção curta, que sobretudo preenche uma lacuna: o artigo nomeava os
quatro code smells do MLCQ e vários test smells sem nunca defini-los. Só uma frase saiu de
outro lugar (a origem do conceito de test smell, que estava nos trabalhos relacionados). O resto
continua onde estava: a definição de production/test code na introdução, a severidade do MLCQ, a
agregação e o JNose na metodologia, as estratégias de binding nos trabalhos relacionados.

**Fontes lidas:**

- van Deursen et al. (2001), relatório técnico SEN-R0119 do CWI: definições de Assertion
  Roulette, Eager Test, Lazy Test e General Fixture; "refactoring test code is different from
  refactoring production code in two ways: (1) there is a distinct set of bad smells involved,
  and (2) improving test code involves additional test-specific refactorings"; "Fowler presents a
  large set of bad smells and refactorings", "his book focuses more on production code"; e "the
  presence of test code smells may indicate that your production code has some bad smells";
- Arcelli Fontana et al. (EMSE 2016, preprint dos autores): definições de Data Class, Feature
  Envy e Long Method;
- Tufano et al. (2016): "Blob Class: a large class with different responsibilities that
  monopolizes most of the system's processing";
- Peruma et al. (tsDetect, 2020): "19 common test smells, i.e., deviations from good unit
  testing programming practices", "part of the catalog of unit test smells", e as regras de
  Unknown Test e Default Test;
- Fowler: o livro não foi lido. No site do autor (bliki "CodeSmell") ele escreve que o termo
  "was first coined by Kent Beck while helping me with my Refactoring book". A frase do artigo
  afirma só isso e o que van Deursen et al. dizem do livro.

**Como atende à nota:**

| Pedido | Onde |
|---|---|
| principais conceitos | definição dos quatro code smells do MLCQ e dos seis test smells citados por nome |
| diferenças e similaridades | "distinct set of smells" e refatorações próprias (diferença); a hipótese de que test smells indicam smells na produção (relação) |
| principais catálogos | Fowler (code smells); van Deursen et al. e o catálogo do tsDetect (test smells) |
| mais frequentes | não incluído: não há fonte lida sobre frequência; anotado nas pendências |

**Motivos de outras escolhas:**

- um parágrafo de síntese sobre a "natureza comum" dos dois tipos de smell foi descartado por
  não ter fonte e por repetir a primeira frase da introdução; ficou só a hipótese de van Deursen;
- a Default Test definida ajuda a entender por que ela não ocorre em nenhum arquivo analisado: a
  regra depende de dois nomes de classe específicos;
- "19 test smells" é número do tsDetect, não dos nossos dados; o trecho foi liberado na lista
  `PERMITIDOS` do conferidor, com o motivo.

**Mudanças auxiliares nos trabalhos relacionados:** a frase "The concept of test smells was
introduced by van Deursen et al.; we detect them with JNose, built on tsDetect" saiu (o conteúdo
foi para o Background); a subseção passou a se chamar *Test-to-code binding*; o parágrafo de
abertura lista os tópicos atualizados ("the binding between tests and production code" no lugar
de "test smell detection and the binding…").

**Texto novo:**

```latex
\section{Background}
\label{sec:background}

\paragraph{Code smells}
Fowler~\cite{fowler1999refactoring} presents a large set of code smells, together with
refactorings that remove them, focused mainly on production
code~\cite{vandeursen2001refactoring}. MLCQ~\cite{madeyski2020mlcq} grades four code smells,
two at the class level and two at the method level. A Blob is a large class with different
responsibilities that monopolizes most of the system's processing~\cite{tufano2016nature}.
A Data Class stores data without providing complex functionality, while other classes
strongly rely on it; a Feature Envy method uses much more data from other classes than from
its own class; and a Long Method centralizes the functionality of a class, with too much
code and high complexity~\cite{fontana2016comparing}.

\paragraph{Test smells}
Van Deursen et al.~\cite{vandeursen2001refactoring} found that refactoring test code
differs from refactoring production code in two ways: it involves a distinct set of smells,
and it requires refactorings specific to tests. They introduced the concept with a first
catalog of test smells. tsDetect~\cite{peruma2020tsdetect}, whose detection rules
JNose~\cite{virginio2020jnose} reuses and extends, detects 19 test smells of the catalog of
unit test smells, defined as deviations from good unit testing practices. The test smells we
refer to by name are Assertion Roulette, several assertions without explanation in a test
method, so that a failing one cannot be identified; Eager Test, a test method that checks
several methods of the object under test; Lazy Test, several test methods that check the
same method using the same fixture; General Fixture, a setup fixture so general that
different tests access only part of it~\cite{vandeursen2001refactoring}; Unknown Test, a
test method with neither an assertion nor an expected exception; and Default Test, a test
class named \texttt{ExampleUnitTest} or
\texttt{ExampleInstrumentedTest}~\cite{peruma2020tsdetect}. Van Deursen et al. also raised
the relation that this study examines: the presence of test smells may indicate that the
production code has smells of its own~\cite{vandeursen2001refactoring}.
```

**Mudanças:** no Overleaf, a nota foi substituída pela seção; no repositório, a seção foi
inserida antes de Related Work. Duas referências novas no `refs.bib` (Fowler 1999; Arcelli Fontana
et al. 2016). A pendência do Background sai da lista; entram duas novas (citar van Deursen na
introdução; smells mais frequentes).

---

## 19. Introdução: origem da hipótese em van Deursen et al.

**Arquivos:** `sections/introduction.tex` (1º parágrafo) e `sections/related.tex` (Background).

**Pedido:** não há comentário do orientador neste trecho; é a pendência aberta na entrada 18. Ao
ler van Deursen et al. para o Background, encontramos a hipótese do nosso estudo no artigo que
criou o conceito de test smell: "the presence of test code smells may indicate that your
production code has some bad smells" (relatório técnico SEN-R0119 do CWI, seção final).

**Nossa proposta:** citar essa origem na introdução, logo depois da "natural expectation", e
tirar a mesma frase do fim do Background.

**Motivos:**

- a frase motiva a pergunta do estudo, então pertence à introdução: a expectativa deixa de ser
  anônima e os estudos empíricos (Tahir, Tufano, Cai) entram em seguida como quem a testou;
- van Deursen et al. falam de test smells indicando smells na produção, o sentido inverso da
  nossa frase; como o estudo mede associação e não causa, os dois sentidos descrevem a mesma
  relação;
- mantê-la também no Background repetiria a mesma afirmação a menos de uma página, num artigo de
  sete páginas; o Background fica com definições e catálogos;
- a nota do orientador sobre diferenças e similaridades continua atendida no Background: test
  smells são "bad smells" do código de teste, removidos por refatoração como os da produção
  (similaridade), com um conjunto próprio de smells e refatorações específicas (diferença). Se o
  orientador quiser a relação explícita no Background, ela pode voltar na próxima rodada.

**Introdução, texto antigo:**

```latex
production code is tested by problematic tests. A few studies support this expectation,
```

**Introdução, texto novo:**

```latex
production code is tested by problematic tests. Van Deursen et al. raised it when they
introduced test smells: the presence of test smells may indicate that the production code
has smells of its own~\cite{vandeursen2001refactoring}. A few studies support this expectation,
```

**Background, texto antigo** (fim do parágrafo *Test smells*):

```latex
\texttt{ExampleInstrumentedTest}~\cite{peruma2020tsdetect}. Van Deursen et al. also raised
the relation that this study examines: the presence of test smells may indicate that the
production code has smells of its own~\cite{vandeursen2001refactoring}.
```

**Background, texto novo:**

```latex
\texttt{ExampleInstrumentedTest}~\cite{peruma2020tsdetect}.
```

**Mudanças:** aplicadas no Overleaf e no repositório. A pendência "Introdução, origem da
hipótese" sai da lista.

---

## 20. Introdução: edições diretas do orientador nas contribuições

**Arquivo:** `sections/introduction.tex`, lista de contribuições.

**Pedido do orientador:** não há comentário nem nota; são edições diretas no texto, sem cor,
feitas pelo orientador no Overleaf em 2026-11-29 (histórico do Overleaf, jean.hauck, 19:14 e
19:15). Por não terem comentário, não entraram na lista de pedidos e não tinham chegado ao
repositório. Foram encontradas ao comparar todos os arquivos do Overleaf com o repositório: só a
introdução divergia, e só nestes trechos.

**Nossa proposta:** trazer as três edições para o repositório como estão no Overleaf.

**Motivos:**

- o Overleaf é a cópia definitiva, e as edições são do orientador;
- a terceira troca "graded classes" por "graded production code". A entrada 16 manteve "class"
  nas contribuições, por ser a nossa unidade de análise; esta edição é uma exceção feita pelo
  próprio orientador e é aceitável porque a primeira contribuição é uma afirmação de novidade,
  próxima do argumento geral. A segunda contribuição continua com "linking a class to every test
  that references it", que descreve a medição.

**Texto antigo:**

```latex
This paper makes four contributions:
\begin{itemize}
  \item To our knowledge, the first study relating the severity of code smells, as graded
  by developers, to the test smells of the tests dedicated to the graded classes.
```

**Texto novo:**

```latex
This paper makes four main contributions:
\begin{itemize}
  \item To our knowledge, this is the first study relating the severity of code smells, as graded
  by developers, to the test smells of the tests dedicated to the graded production code.
```

**Mudanças:** aplicadas só no repositório; o Overleaf já tinha este texto. Repositório e Overleaf
ficam idênticos em todos os arquivos.

---

## 21. Revisão de consistência após as entradas 1 a 20

**Arquivos:** `sections/introduction.tex`, `sections/related.tex`, `sections/methodology.tex`.

**Pedido:** não há comentário do orientador; é uma revisão do artigo inteiro, feita depois das
mudanças das entradas 1 a 20, para ver se alguma delas deixou o texto inconsistente.

**Nossa proposta e motivos:**

1. **Roteiro da introdução:** o último parágrafo listava as seções a partir de Related Work; com o
   Background (entrada 18), a seção II passou a ser o Background e precisava aparecer no roteiro.
2. **Parágrafo de Cai:** dizia "class-level code smells (Blob, Data Class, Feature Envy, and Long
   Method)", o que contradiz o Background e a metodologia: dois desses smells são de classe e
   dois de método. O erro já existia, mas o Background o deixou visível.
3. **Grafia dos smells na metodologia:** estava em minúsculas ("blob and data class…"), enquanto
   o Background e os trabalhos relacionados usam iniciais maiúsculas, como a literatura.
4. **Síntese dos trabalhos relacionados:** dizia que o trabalho sobre test smells forneceu
   "detectors and strategies to link tests"; os detectores (tsDetect, JNose) saíram dos trabalhos
   relacionados e foram para o Background (entrada 18), então a síntese passa a citar só o que a
   seção discute.

**Conferido e mantido:** "A few studies" no resumo, na introdução e nos trabalhos relacionados;
a escala e os quatro smells do MLCQ entre introdução, Background e metodologia; os 19 test smells
do tsDetect e os 20 da configuração padrão do JNose ("reuses and extends"); "graded production
code" na 1ª contribuição e "each judged class" na 4ª (entrada 20); van Deursen et al. citados na
introdução como origem da hipótese antes de o Background defini-los.

**Mudanças (texto antigo → novo):**

`sections/introduction.tex`:

```latex
Section~\ref{sec:related} discusses related work, Section~\ref{sec:design} describes the
study design,
```

```latex
Section~\ref{sec:background} introduces code smells and test smells,
Section~\ref{sec:related} discusses related work, Section~\ref{sec:design} describes the
study design,
```

`sections/related.tex`:

```latex
severity of class-level code smells (Blob, Data Class, Feature Envy, and Long Method), as
```

```latex
severity of four code smells (Blob, Data Class, Feature Envy, and Long Method), as
```

`sections/related.tex`:

```latex
work on test smells has provided
detectors and strategies to link tests to the production code they test.
```

```latex
work on test smells has provided
strategies to link tests to the production code they test.
```

`sections/methodology.tex`:

```latex
blob and data class for classes,
feature envy and long method for methods.
```

```latex
Blob and Data Class for classes,
Feature Envy and Long Method for methods.
```

`sections/methodology.tex`:

```latex
several methods judged for long method);
```

```latex
several methods judged for Long Method);
```

Aplicadas no Overleaf e no repositório.

---

## 22. Introdução: menos repetição nos parágrafos de método e de resultados

**Arquivo:** `sections/introduction.tex` (3º e 4º parágrafos). Aplicado também na cópia da
disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo. A introdução tinha os
elementos certos, mas dizia algumas coisas duas vezes.

**Nossa proposta e motivos:**

1. **Resultados ditos duas vezes.** O 4º parágrafo resumia os resultados e, logo depois, as
   contribuições 2 e 3 repetiam os mesmos achados (tamanho do teste, binding, relação no máximo
   pequena). O parágrafo passou a dizer só o resultado (a contagem bruta cresce com a severidade,
   a densidade não); as contribuições, editadas pelo orientador na entrada 20, ficaram como
   estavam e dizem por quê e quanto.
2. **Detalhe do MLCQ no passo (i).** Número de revisores, escala e commit registrado estão na
   metodologia (seção do MLCQ) e, em parte, no resumo. O orientador pediu os passos explicados
   "brevemente" (entrada 7).
3. **Novidade dita três vezes.** Saiu a frase do 3º parágrafo ("to our knowledge, no study has
   related such judgments…"), que era proposta nossa (entrada 7); ficam a contribuição 1, com a
   redação do orientador, e a subseção *Developer judgments*.

**O que saiu e onde continua:** revisores, escala e commit na metodologia; "rule out a moderate or
large association, though not a small one" na contribuição 3, no resumo e na resposta da RQ1; o
"precise null result" do binding na contribuição 2, no resumo e na resposta da RQ3.

**Mudanças (texto antigo → novo):**

```latex
took the code smells, with their severity, from MLCQ~\cite{madeyski2020mlcq}, in which
\FrevisoresMlcq{} professional developers graded four code smells in open-source Java
projects, from none to critical, at a recorded commit; (ii) we collected the test smells
```

```latex
took the severity of four code smells, graded by professional developers, from
MLCQ~\cite{madeyski2020mlcq}; (ii) we collected the test smells
```

```latex
information a team can use to decide where to look first, and, to our knowledge, no study
has related such judgments to the tests of the judged code. The resulting data set has
```

```latex
information a team can use to decide where to look first. The resulting data set has
```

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

```latex
Counted without dividing by test size, test smells grow with code smell severity, in the
direction reported by earlier studies; measured as density, they are not associated with
severity, neither in aggregate nor for any individual test smell.
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 23. Introdução: "the studies above" e o controle do tamanho do teste

**Arquivo:** `sections/introduction.tex` (2º parágrafo). Aplicado também na cópia da disciplina
de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo. "The studies above"
parecia se referir a estudos ainda não citados.

**Nossa proposta e motivos:**

1. **Referência ambígua.** Os estudos são os do 1º parágrafo (Tahir, Tufano e Cai), mas as
   citações mais próximas da frase são Spadini e Martins, no próprio 2º parágrafo, que não são
   os estudos em questão. A frase passa a nomeá-los pelo que fazem: "the studies that report the
   relation", com a palavra que o parágrafo já usa ("The relation matters", "Whether the relation
   holds").
2. **Afirmação mais forte que a fonte.** "Do not control for test size" vale para o Tahir, que diz
   não controlar, mas Tufano e Cai apenas não relatam controle algum. A síntese dos trabalhos
   relacionados já usa "no reported control" por esse motivo; a introdução passa a dizer o mesmo.
   O Spadini controla o tamanho, mas estuda outra relação (test smells e defeitos), por isso não
   entra na frase.

**Mudanças (texto antigo → novo):**

```latex
linked to tests decides which tests are measured. The studies above do not control for
test size, and it remains open
```

```latex
linked to tests decides which tests are measured. The studies that report the relation do
not report a control for test size, and it remains open
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 24. Introdução: frase do pacote de replicação sem a parte de método

**Arquivo:** `sections/introduction.tex` (frase depois das contribuições). Aplicado também na
cópia da disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo, com a pergunta se a
frase era relevante o bastante para estar ali.

**Nossa proposta e motivos:**

1. **A disponibilidade fica.** Revisores procuram cedo se há pacote de replicação, e a introdução é
   o lugar natural do link, que entra quando houver o DOI do dataset (pendência).
2. **"Every number in this paper is generated from them" sai.** É detalhe de método e já está na
   subseção *Reproducibility* da metodologia, de forma mais precisa (macros geradas por um script e
   um conferidor), e na legenda da figura do pipeline. A menção ao pacote no fim da conclusão fica,
   porque tem outra função: trabalhos futuros podem partir dos dados.

**Mudanças (texto antigo → novo):**

```latex
All data, scripts, and audit spreadsheets are available in a replication package, and
every number in this paper is generated from them.
```

```latex
All data, scripts, and audit spreadsheets are available in a replication package.
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 25. Metodologia: regra dos grupos de evidência por arquivo

**Arquivo:** `sections/methodology.tex` (parágrafo depois do *Label used*). Aplicado também na
cópia da disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo, com a pergunta de onde
as comparações de grupos foram usadas (RQ1: confirmados × limpos e confirmados × disputados;
RQ2: contagem bruta × densidade entre confirmados e limpos).

**Nossa proposta e motivos:**

1. **Texto e script divergiam.** O artigo definia *confirmed* como "the majority graded above
   none"; pelo texto, uma unidade com um único revisor positivo seria confirmada. No script
   (`steps/step2-binding/tools/normalizar_mlcq.py`, `estrato_de`), confirmada exige dois ou mais
   revisores e maioria estrita (mais da metade); o positivo de revisor solitário é uma categoria à
   parte. A definição passa a dizer isso, e "more than half" deixa explícito que um empate (1 de 2)
   é disputado.
2. **Faltava a regra do arquivo.** As unidades eram classificadas, mas as comparações são entre
   arquivos, e o texto não dizia como o arquivo herda o grupo. A regra, conferida em
   `steps/step3-analise/tools/variaveis.py` (`grupo_arquivo`): confirmado se alguma unidade é
   confirmada; limpo se todas são limpas; disputado se alguma é disputada, nenhuma confirmada e
   nenhuma é positivo de revisor solitário; qualquer arquivo sem unidade confirmada e com positivo
   de revisor solitário fica fora dos grupos. Isso também explica por que os grupos não somam o
   total de arquivos.

Não é análise nova: só descreve o que os scripts já faziam; nenhum número muda.

**Mudanças (texto antigo → novo):**

```latex
For the group comparisons we also classify each unit by strength of evidence:
\emph{confirmed} (the majority graded above none), \emph{clean} (all reviewers graded
none), and \emph{disputed} (someone graded above none, but not the majority).
```

```latex
For the group comparisons we also classify each unit by strength of evidence:
\emph{confirmed} (two or more reviewers, and more than half graded above none),
\emph{clean} (all reviewers graded none), and \emph{disputed} (someone graded above none,
but not more than half). A file is confirmed if any of its units is confirmed, clean if
all of its units are clean, and disputed if some unit is disputed and none is confirmed.
A file with no confirmed unit and a positive unit graded by a single reviewer belongs to
no group, since the cross-check never ruled on that unit.
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 26. Metodologia: relação JNose–tsDetect dita só no Background

**Arquivo:** `sections/methodology.tex` (parágrafo *Detector*). Aplicado também na cópia da
disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo: a frase de que o JNose
reusa e estende as regras do tsDetect estava repetida.

**Nossa proposta e motivos:**

1. **Fica no Background.** Lá a relação explica por que as definições de test smells vêm do
   tsDetect, sendo o JNose a ferramenta usada (entrada 18).
2. **Sai da metodologia.** No *Detector* importa a ferramenta e a versão, para reprodução, e isso
   fica. A metodologia vem logo depois do Background, então o leitor já conhece a relação.
3. O tsDetect continua citado no Background; a referência não fica órfã.

**Mudanças (texto antigo → novo):**

```latex
version 2.5.0
(jnose-core 0.9.4), which reuses and extends the detection rules of
tsDetect~\cite{peruma2020tsdetect}. We use
```

```latex
version 2.5.0
(jnose-core 0.9.4). We use
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 27. Metodologia: defeito do detector encontrado por nós, não "conhecido"

**Arquivo:** `sections/methodology.tex` (parágrafo do defeito de classe aninhada). Aplicado também
na cópia da disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo, com a pergunta se "a
known defect" não exigia citar uma fonte.

**Nossa proposta e motivos:**

1. **Não há fonte.** O defeito foi encontrado por nós, lendo o código do `flowClass` no
   jnose-core (README do step 1, seção 5). Procuramos nos repositórios do JNose no GitHub
   (arieslab/jnose: 64 issues e PRs; arieslab/jnose-core: 5; jnose-dataset e JNose-Validation:
   nenhuma) e nenhum trata de classe aninhada ou do nome reportado da classe de teste; o mais
   próximo, arieslab/jnose#37, trata de arquivos de teste não encontrados. A busca no código pela
   API exige login, então ficou restrita a issues e PRs.
2. **"Known" pedia referência.** No artigo, "a known defect" soa como algo relatado por outros; a
   frase passa a dizer de onde veio. O resto do parágrafo não muda.

**Mudanças (texto antigo → novo):**

```latex
\paragraph{A known defect of the detector}
JNose names a test class after the \emph{last} class declaration it visits. In files with
```

```latex
\paragraph{A defect of the detector}
Reading the source code of the detector, we found that JNose names a test class after the
\emph{last} class declaration it visits. In files with
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 28. Metodologia: "robustness check" no lugar de "sensitivity analyses"

**Arquivo:** `sections/methodology.tex` (parágrafo do defeito do detector e parágrafo da
densidade). Aplicado também na cópia da disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo, com a pergunta se a
análise com e sem as classes afetadas pelo defeito de classe aninhada foi de fato feita.

**Conferido:** foi. `steps/step3-analise/analises/02-por-test-smell/dados/por_test_smell.csv` tem
os 20 smells, em contagem bruta e densidade, nos recortes `todas` e `sem_nome_divergente`;
`steps/step3-analise/analises/06-robustez/dados/robustez.csv` repete a RQ1 nos mesmos dois
recortes. Os resultados relatam os dois (*Individual smells* e o parágrafo de robustez da RQ1).

**Nossa proposta e motivos:** o texto chamava essa verificação de "sensitivity analyses", no
plural, enquanto a metodologia a descreve no parágrafo *Robustness* e os resultados falam em "the
two robustness checks". Das duas verificações, só uma é com e sem as classes afetadas (a outra é
o bootstrap por repositório). O termo passa a ser o mesmo nos três lugares, e o plural sai.
"Sensitivity analyses" era redação nossa (entrada 7), não do orientador.

**Mudanças (texto antigo → novo):**

```latex
them; the per-smell analysis of RQ1 and the sensitivity analyses report results with and
without them.
```

```latex
them; the per-smell analysis of RQ1 and one of its robustness checks report results with
and without them.
```

```latex
denominator; the sensitivity analysis without these files addresses this.
```

```latex
denominator; the robustness check without these files addresses this.
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.

---

## 29. Metodologia: as duas estratégias do ramo determinístico são convenções de nome

**Arquivo:** `sections/methodology.tex` (subseção *Test-to-Code Binding*). Aplicado também na
cópia da disciplina de escrita científica.

**Pedido:** não há comentário do orientador; veio da releitura do artigo. A dúvida era se o
binding contradizia os trabalhos relacionados: lá o ramo determinístico "relies on" convenções de
nome (Van Rompaey e Demeyer); aqui uma das estratégias é a resolução do próprio JNose.

**Conferido:** não há contradição. No artigo de Van Rompaey e Demeyer, *Naming Convention* casa
teste e produção por "typical naming schemes" (o nome da unidade com "Test" antes ou depois) e o
script "can be tailored to the actual naming convention applied within a project". A resolução do
JNose, que desmontamos, é essa convenção seguida de busca pelo nome do arquivo; a estratégia
*Convention* é a mesma ideia ajustada aos sufixos comuns em Java.

**Nossa proposta e motivos:** o texto já estava correto, mas a ligação só aparecia no meio do item
do JNose, e o leitor podia tomar "Exact path" como um terceiro critério sem relação com a
literatura. Três palavras na frase que forma o ramo dizem o que as duas estratégias têm em comum.
Foi descartada uma versão com nova citação de Van Rompaey e Demeyer, que o item *Convention* já
cita duas linhas acima. A frase da desmontagem do JNose fica: é ela que sustenta que a resolução
da ferramenta é uma convenção de nome.

**Mudanças (texto antigo → novo):**

```latex
The first two strategies form the \emph{deterministic} branch:
```

```latex
The first two strategies, both naming conventions, form the \emph{deterministic} branch:
```

Aplicadas no Overleaf principal, na cópia da disciplina e no repositório.
