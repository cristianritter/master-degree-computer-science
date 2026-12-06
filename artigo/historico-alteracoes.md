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
