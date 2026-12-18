# Exposition informed by Paul R. Halmos

Use this reference for a Halmos request or a substantial exposition revision. The introductory default in [REFERENCE.md](../REFERENCE.md) governs throughout: write human-readable paper proofs for a reader new to the topic, explain the necessary background, and justify load-bearing steps. Apply the practices below to the mathematical subject and the paper's established voice.

## Practices

**Reader and voice.** Write for a mathematically capable reader who is new to this particular topic. Use the paper's established voice, with a professional, inclusive “we” when helpful. Prefer direct declarative sentences to repeated announcements about what the author will do. Keep definitions, scope, and inference precise in ordinary mathematical prose.

**Purpose before machinery.** Before introducing an unfamiliar definition, lemma, or construction, explain the mathematical need it serves. Make the target visible. When a definition must have a particular property to do its job, state that property and verify it after giving the definition. Distinguish motivation from proof.

**Explain the decisive choice.** If a witness, auxiliary function, bound, substitution, or parameter would otherwise look arbitrary, show the condition it is designed to satisfy and explain how the choice meets it. Present enough successful reasoning to make the construction intelligible; omit incidental search history. A nonroutine proof still needs the short organizing explanation required by the main reference. Let that explanation do mathematical work rather than merely name a technique.

**Use examples to expose structure.** Where an example would clarify a new abstraction, choose a small one that displays the mechanism. Revisit it as later concepts become available when that helps the exposition. Use a counterexample when it explains why a hypothesis or distinction matters. Keep illustration and general proof distinct, and give the argument that covers the general case.

**Make notation earn its place.** Introduce symbols when their roles become clear. Give their domains and dependencies; retain notation that makes those dependencies easier to see. Remove unused letters and avoid unnecessary new terminology. Use the same words for the same concept. When two definitions or claims differ in one condition, draw attention to that difference instead of varying the vocabulary.

**Let prose explain the calculation.** Use displays for expressions and calculations that readers need to inspect. Explain why a consequential transformation is being made and what the resulting expression accomplishes. Neither a bare chain of formulas nor a prose transcription of every algebraic operation is automatically explanatory. Keep all steps needed by the intended reader.

**Revise for the reader's next question.** Ask where the reader would first wonder why something is true, why it is being introduced, or how it relates to the goal. Supply that answer at the relevant point. Remove repetition that adds no reason or orientation; retain reminders that prevent confusion about background, scope, or dependencies. An intuitive explanation followed by a precise treatment that adds detail, or a recap identified as a recap, provides orientation in this sense (see the [Hamkins reference](hamkins-exposition.md)). Use lemmas when they reveal reusable reasoning or make the main argument easier to follow.

**Preserve mathematical obligations.** Retain the main reference's correctness checks, method announcements, roadmap conventions, and explanatory defaults. Do not replace a general argument with a suggestive instance, an unexplained “and so on,” or a claim of obviousness. Computational evidence supports the human argument where relevant; it does not replace its explanation. Do not add humor, aphorisms, or historical mannerisms merely to make the prose sound like its model.

## Annotated examples

These examples are original illustrations of the practices above, not passages by Halmos. The abbreviated openings show what explanatory work the revision adds.

### A quotient construction: explain the possible ambiguity

Assumed background: sets, functions, and equivalence relations. Equivalence classes and the quotient set are introduced here.

An inadequate abbreviated presentation would be: “Put \(g([x])=f(x)\). This is well-defined because \(f\) is constant on equivalence classes.” The omitted point is precisely what a reader encountering quotient constructions needs to understand: why naming a class by one of its elements might cause ambiguity, and why this hypothesis removes it.

**Proposition.** Let \(X,Y\) be sets, let \(\sim\) be an equivalence relation on \(X\), and let \(f:X\to Y\) satisfy, for all \(x,y\in X\),

\[
x\sim y\quad\Longrightarrow\quad f(x)=f(y).
\]

For \(x\in X\), its equivalence class is \([x]=\{z\in X:z\sim x\}\); the quotient set \(X/{\sim}\) is the set of these classes. There is a unique function \(g:X/{\sim}\to Y\) such that \(g([x])=f(x)\) for every \(x\in X\).

**Idea.** We want to assign a value to a whole class by using the value of one of its members. The same class can have different representatives. The hypothesis on \(f\) is what makes the proposed value independent of that choice. We check this first, then prove uniqueness.

**Proof.** Given a class \([x]\), assign it the value \(f(x)\), which belongs to \(Y\). Suppose that the same class is also written as \([y]\). Reflexivity gives \(x\in[x]\), so \([x]=[y]\) implies \(x\in[y]\), which means \(x\sim y\). Our hypothesis therefore gives \(f(x)=f(y)\). Both representatives yield the same value.

Every member of \(X/{\sim}\) has the form \([x]\), by its definition. Thus the assignment supplies one unambiguous value in \(Y\) for each member of the quotient set, and defines the required function \(g\).

For uniqueness, suppose that \(h:X/{\sim}\to Y\) also satisfies the stated condition. At every class \([x]\), we have \(h([x])=f(x)=g([x])\). The functions agree throughout their domain, so \(h=g\). Hence the required function exists and is unique. ▪

The extra explanation identifies the mathematical obstruction and resolves it. It does not merely decorate the assertion of well-definedness. The argument also applies when \(X\) is empty: the quotient is empty and the conditions specify the unique empty function.

### An epsilon–delta choice: derive the bound before choosing the parameter

Assumed background: real arithmetic, absolute value, the triangle inequality, and the epsilon–delta definition of continuity. The definition is recalled in the proof.

Simply opening with \(\delta=\min\{1,\varepsilon/(2|a|+1)\}\) gives the reader a choice to verify but does little to explain how it arose.

**Proposition.** The real function \(f(x)=x^2\) is continuous at every real number.

**Idea.** Factor the difference of the squares. One factor is the distance from \(x\) to \(a\); the other stays bounded if we first restrict \(x\) to a fixed neighborhood of \(a\).

**Proof.** Fix a real number \(a\). To prove continuity at \(a\), we must show that, for every \(\varepsilon>0\), there is a \(\delta>0\) such that every real \(x\) with \(|x-a|<\delta\) satisfies \(|x^2-a^2|<\varepsilon\). Let \(\varepsilon>0\).

The factorization

\[
|x^2-a^2|=|x-a|\,|x+a|
\]

shows what we need to control. If \(|x-a|<1\), the triangle inequality gives

\[
|x+a|=|(x-a)+2a|\leq |x-a|+2|a|<1+2|a|.
\]

In this neighborhood, making \(|x-a|\) smaller than \(\varepsilon/(2|a|+1)\) will make the product smaller than \(\varepsilon\). We therefore choose

\[
\delta=\min\left\{1,\frac{\varepsilon}{2|a|+1}\right\}.
\]

Both numbers in the minimum are positive, so \(\delta>0\). Let \(x\) be a real number with \(|x-a|<\delta\). The bound just obtained applies, and

\[
|x^2-a^2|\leq |x-a|(2|a|+1)
<\delta(2|a|+1)\leq\varepsilon.
\]

This proves continuity at \(a\). Since \(a\) was an arbitrary real number, the function is continuous everywhere on the real line. ▪

The verification remains explicit. The change is that the two restrictions on \(\delta\) now have a visible purpose before they are combined.

## Sources and selective adaptation

The practices above adapt selected advice and examples from these works; they are not quotations or a claim that Halmos uniformly followed them. The source texts are not bundled with this skill.

- Paul R. Halmos, *How to Write Mathematics*: audience (§4), organization and recurring examples (§§5, 8), honesty and exceptional cases (§§10–11), repetition and voice (§§12–13), terminology and notation (§§14–17), and adapting a model writer (§20).
- *Naive Set Theory*: preface, pp. v–vi; unions, §4, pp. 12–14; and the motivation and verification of ordered pairs, §6, pp. 22–23.
- *Finite-Dimensional Vector Spaces*: preface, p. v; and §5, pp. 7–8, explaining empty sums and the independence of the empty family before revisiting examples.
- *Measure Theory*: preface, pp. v–vi; §0, p. 2, discussing dependencies; and §1, p. 9, fixing the ambient space and explaining notation.

Explanatory completeness takes priority over omissions made for other audiences. *Naive Set Theory* explicitly presents sketches and hints; §16 of the essay (p. 18) permits some small representative cases and informal continuations. In this skill, a reader must still be shown why the reasoning covers the stated domain. A useful small example introduces the mechanism; the general argument remains necessary.

Halmos permits cautious uses of “obvious” (§10, p. 11); Branden's stronger preference requires the reason at a load-bearing step. His objection to calling theorems equivalent (§14, p. 15) is not a prohibition on equivalence results, including equivalence over a specified base theory. Preserve useful logical notation when logic is the subject, and retain contemporary terminology and the paper's established conventions.
