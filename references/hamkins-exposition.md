# Exposition and mathematical habits informed by Joel David Hamkins

Use this reference when a proof feels too dense, when revising a paper proof for a fuller and more readable presentation, or when a request draws on Joel David Hamkins's proof-writing advice. The governing preference in [REFERENCE.md](../REFERENCE.md) applies throughout: write rigorous, introductory, human-readable paper proofs with minimal assumed background, giving the reasoning room to breathe while justifying every load-bearing step.

## Practices

**Give dense arguments room to breathe (fuller presentation).** Reader feedback often identifies a valid proof as too dense when several logical moves, definitions, or citations are compressed into a single sentence or paragraph. Slow down at load-bearing transitions. Give each major move its own stage or paragraph, state intermediate milestones before moving on, and unpack what each cited lemma or hypothesis contributes. A fuller presentation is not padding: it removes cognitive friction without adding irrelevant detours.

**Express key ideas more than once, in different ways.** When a definition, construction, or step carries substantial mathematical content, say it in two registers: first in plain, intuitive language that reveals the idea, and then in precise mathematical form with the details verified. At the close of a long stage, briefly restate in words what has been established and how it advances the main goal.

**Unpack layered notation and insert guiding type-nouns.** Notation that stacks subscripts, superscripts, iterated maps, or quotient operations can hide simple ideas behind a wall of symbols. Pause to read dense notation aloud in prose before manipulating it. Insert guiding descriptive words that name the types of mathematical objects—write “the function \(g\) is injective on the set \(A\)” rather than bare “\(g\) is injective on \(A\)”—and separate adjacent mathematical expressions with words rather than relying on punctuation alone.

**Warm up with a concrete case before high abstraction.** When a general theorem involves multiple parameters or an unfamiliar abstraction, working through a concrete special case first can reveal the mechanism with one fewer layer of abstraction—even when the concrete case later follows as a corollary of the general result. A warm-up may be an illustrative remark or a fully proved special case stated as its own result (as in *Examples and Extensions*, Ex. 1.5). Either way, keep it clearly separate from the general proof: examples illuminate ideas, prove existential claims, and refute universals, but they never substitute for a general argument.

**Keep theorem–proof discipline explicit.** Formulate a clear, declarative theorem, proposition, or lemma statement before proving it, so that what is claimed cannot drift mid-proof. Give major concepts formally set-out definitions, define minor terms explicitly in running prose, and supply a proof for every corollary—even when it is only one or two sentences connecting the corollary to an earlier theorem.

**Choose proof forms flexibly and look for a more illuminating argument.** Proof methods are mathematical tools, not rigid compartments. Ordinary induction, strong induction, and minimum-counterexample arguments all rest on the impossibility of a minimal counterexample; choose whichever valid form fits the problem most cleanly. After finding one correct proof, ask whether a simpler, clearer, or more insightful argument exists, or whether an alternative perspective reveals why the result holds. Keep optional alternative proofs or further generalizations cleanly separated from the requested theorem unless the paper calls for them.

**Test structure with invariants, isomorphisms, and trivial or boundary cases.** When showing that one configuration or structure cannot be transformed into or identified with another, look for an invariant—a quantity or structural property preserved by the allowed operations or isomorphisms—and show that the two objects disagree on it. Take empty, zero, single-element, and degenerate cases seriously: when the definitions admit them, they are genuine instances that quickly expose missing hypotheses or overly broad claims; when a hypothesis excludes them, they often show why it is needed.

**Use diagrams and metaphors with verbal justification and safeguards.** A well-designed diagram or intuitive metaphor can produce immediate conceptual insight. Always pair a diagram with clear verbal explanation—never treat obscurity or wordlessness as a virtue—and check that a particular drawing does not smuggle in an unproved special-case assumption (such as an intersection lying inside a figure when it could lie outside).

**Criticize and review arguments with lawyerly precision.** Read definitions and claims literally, checking whether terms are used with their exact stated meanings. When diagnosing a flawed proof, test the claim on small or boundary cases when useful; then walk sentence by sentence to locate the exact invalid inference, distinguishing a counterexample to the claim from a counterexample to that inference.

## Annotated examples

These examples adapt exercises from *Examples and Extensions* (Ex. 14.11 for Example 1; Ex. 1.5 and 1.9 for Example 2) to illustrate the practices above, especially turning a valid but overly dense proof into a fuller presentation. Their wording, compressed drafts, and commentary are written for this skill and do not reproduce Hamkins's text.

### Example 1: De-densifying an order-non-isomorphism proof

Assumed background: sets, bijections, and partial orders. Order isomorphisms and order invariants are explained at the point of use.

**Too dense (valid, but compressed).** Consider proving that the positive integers under divisibility, \((\mathbb{Z}^+, \mid)\), are not order-isomorphic to the finite subsets of \(\mathbb{N}\) under inclusion, \((\mathcal{P}_{\mathrm{fin}}(\mathbb{N}), \subseteq)\):

> *Overly dense draft:* Suppose \(f:\mathbb{Z}^+\to\mathcal{P}_{\mathrm{fin}}(\mathbb{N})\) is an order isomorphism. Since \(1\) is least, \(f(1)=\emptyset\). Now \(4\) has three positive divisors, so \(f(4)\) has three subsets, impossible since \(|\mathcal{P}(f(4))|=2^{|f(4)|}\neq 3\). ▪

Each step is valid under the supposition that \(f\) exists, yet a reader new to order isomorphisms must reconstruct four hidden bridges: what an order isomorphism preserves, why, for each \(n\in\mathbb{Z}^+\), the elements at or below \(n\) correspond bijectively to the elements at or below \(f(n)\), why every subset of the finite set \(f(4)\) is itself finite and so belongs to \(\mathcal{P}_{\mathrm{fin}}(\mathbb{N})\), and why \(2^{k}\) can never equal \(3\) for a nonnegative integer \(k\).

**Fuller presentation (paced, unpacked, and invariant-driven).**

**Proposition.** Let \(\mathbb{Z}^+\) denote the set of positive integers ordered by divisibility (\(a \mid b\)), and let \(\mathcal{P}_{\mathrm{fin}}(\mathbb{N})\) denote the set of all finite subsets of \(\mathbb{N}\) ordered by inclusion (\(A \subseteq B\)). Then the two partial orders \((\mathbb{Z}^+, \mid)\) and \((\mathcal{P}_{\mathrm{fin}}(\mathbb{N}), \subseteq)\) are not order-isomorphic.

**Idea.** An order isomorphism preserves every property defined purely in terms of the order relation. In particular, it matches the elements at or below a given element (including the element itself) with the elements at or below its image, so the two counts agree. In \((\mathbb{Z}^+,\mid)\), the elements at or below the integer \(4\) are its positive divisors \(1\), \(2\), and \(4\): there are three. In \((\mathcal{P}_{\mathrm{fin}}(\mathbb{N}),\subseteq)\), the elements at or below a finite set are its subsets, and their number is always a power of two. Since three is not a power of two, no isomorphism can exist.

**Proof.** Recall that an *order isomorphism* from \((\mathbb{Z}^+, \mid)\) to \((\mathcal{P}_{\mathrm{fin}}(\mathbb{N}), \subseteq)\) is a bijection \(f : \mathbb{Z}^+ \to \mathcal{P}_{\mathrm{fin}}(\mathbb{N})\) such that, for all positive integers \(a\) and \(b\),

\[
a \mid b \quad \Longleftrightarrow \quad f(a) \subseteq f(b).
\]

Suppose, to the contrary, that such an order isomorphism \(f\) exists.

First, we check that \(f\) preserves, for each element, the number of elements at or below it. Fix a positive integer \(n\), and let \(D(n) = \{d \in \mathbb{Z}^+ : d \mid n\}\) be the set of positive divisors of \(n\). Let \(S = f(n)\), which is a finite subset of \(\mathbb{N}\), and let \(\mathcal{P}(S) = \{A \subseteq \mathbb{N} : A \subseteq S\}\) be the set of all subsets of \(S\). Because every subset of a finite set is finite, every member of \(\mathcal{P}(S)\) belongs to \(\mathcal{P}_{\mathrm{fin}}(\mathbb{N})\).

We claim that restricting \(f\) to \(D(n)\) yields a bijection from \(D(n)\) onto \(\mathcal{P}(S)\). If \(d \in D(n)\), then \(d \mid n\), so the order-isomorphism condition gives \(f(d) \subseteq f(n) = S\); thus \(f(d) \in \mathcal{P}(S)\). Because \(f\) is injective on \(\mathbb{Z}^+\), its restriction to \(D(n)\) is injective. To see surjectivity onto \(\mathcal{P}(S)\), let \(A \in \mathcal{P}(S)\); as noted above, \(A \in \mathcal{P}_{\mathrm{fin}}(\mathbb{N})\). Since \(f\) is surjective onto \(\mathcal{P}_{\mathrm{fin}}(\mathbb{N})\), there exists a positive integer \(d\) with \(f(d) = A\). Because \(f(d) = A \subseteq S = f(n)\), the reverse direction of the order-isomorphism condition yields \(d \mid n\), so \(d \in D(n)\). Hence \(f\) maps \(D(n)\) bijectively onto \(\mathcal{P}(S)\). The set \(D(n)\) is finite, since every positive divisor of \(n\) lies in \(\{1,\dots,n\}\), and \(\mathcal{P}(S)\) is finite because \(S\) is; the two sets therefore have the same number of elements:

\[
|D(n)| = |\mathcal{P}(S)|.
\]

Now apply this invariant to the integer \(n = 4\). Its positive divisors are \(1\), \(2\), and \(4\), so \(|D(4)| = 3\). On the other hand, letting \(k = |f(4)| \ge 0\) be the number of elements in the finite set \(f(4)\), a \(k\)-element set has exactly \(2^k\) subsets (each element may independently be included or omitted). Therefore \(|\mathcal{P}(f(4))| = 2^k\), which gives

\[
2^k = 3.
\]

No nonnegative integer \(k\) satisfies \(2^k = 3\): for \(k = 0\) we have \(2^0 = 1\), for \(k = 1\) we have \(2^1 = 2\), and for every integer \(k \ge 2\) we have \(2^k \ge 4 > 3\). This contradiction rejects the assumption that an order isomorphism \(f\) exists. Consequently, \((\mathbb{Z}^+, \mid)\) and \((\mathcal{P}_{\mathrm{fin}}(\mathbb{N}), \subseteq)\) are not order-isomorphic. ▪

Notice what the fuller presentation adds without padding: it unpacks the definition of order isomorphism, names the two down-sets clearly, proves the invariant property in its own paragraph before evaluating it at \(n = 4\), uses guiding type-nouns (“the integer \(n = 4\)”, “the finite set \(f(4)\)”), and explicitly closes the arithmetic contradiction. It also drops the unused remark \(f(1) = \emptyset\) from the compressed draft—showing that fullness does not mean retaining irrelevant observations.

### Example 2: Concrete warm-up before a general proof, and precise line-by-line review

Assumed background: basic divisibility and prime factorization (every integer \(n \ge 2\) factors uniquely into primes up to order).

**Warming up before a general claim.** Suppose a paper needs the following fact.

**Proposition.** For every prime \(p\), every positive integer \(k\), and every integer \(a\), if \(p \mid a^k\), then \(p \mid a\).

With an arbitrary prime, an arbitrary exponent, and an indexed factorization in play at once, a reader new to factorization arguments can lose the mechanism. A labelled warm-up with \(p = 5\) and \(k = 2\) shows it with fewer moving parts.

**Warm-up (illustration, not the general proof).** Let \(a\) be an integer, and suppose that \(5 \mid a^2\). If \(a = 0\), then \(5 \mid a\), because \(0 = 5 \cdot 0\). If \(a = \pm 1\), then \(a^2 = 1\), which \(5\) does not divide, so this case cannot occur. Otherwise \(|a| \ge 2\), and we write \(|a| = q_1 \cdots q_r\) as a product of primes. Then \(a^2 = q_1^2 \cdots q_r^2\) is a prime factorization of \(a^2\) in which only the primes \(q_1, \dots, q_r\) occur. Since \(5 \mid a^2\) and \(a^2 > 0\), we have \(a^2 = 5b\) for a positive integer \(b\). If \(b = 1\), then \(a^2 = 5\) is itself a prime factorization; otherwise, factoring \(b \ge 2\) into primes gives a prime factorization of \(a^2\) that includes \(5\). By uniqueness of prime factorization, \(5\) is one of \(q_1, \dots, q_r\), so \(5 \mid |a|\) and hence \(5 \mid a\). What made this work is that \(5\) is prime: it can enter the factorization of \(a^2\) only through \(a\).

**Proof (general case).** Let \(p\) be a prime, \(k\) a positive integer, and \(a\) an integer with \(p \mid a^k\). If \(a = 0\), then \(p \mid a\). If \(a = \pm 1\), then \(a^k = \pm 1\), which no prime divides, so this case cannot occur. Otherwise \(|a| \ge 2\); write \(|a| = q_1 \cdots q_r\) as a product of primes. Then \(|a^k| = q_1^k \cdots q_r^k\) is a prime factorization in which only \(q_1, \dots, q_r\) occur. Since \(p \mid a^k\) and \(a^k \neq 0\), taking absolute values gives \(|a^k| = pb\) for a positive integer \(b\). If \(b = 1\), then \(|a^k| = p\) is itself a prime factorization; otherwise, factoring \(b \ge 2\) gives a prime factorization of \(|a^k|\) that includes \(p\). By uniqueness, \(p\) is one of \(q_1, \dots, q_r\), so \(p \mid |a|\) and hence \(p \mid a\). ▪

**Sentence-by-sentence critique of a flawed proof.** Suppose a draft claims: *“For every integer \(m \ge 2\) and every integer \(a\), if \(m \mid a^2\), then \(m \mid a\).”* And offers: *“Write \(a^2 = mc\) for some integer \(c\). Since \(m\) divides the product \(a \cdot a\), \(m\) divides \(a\).”*

A helpful review does not merely reply “False; try \(m = 4\).” Following Hamkins's review discipline:
1. **Check the claim with a counterexample:** Take \(m = 4\) and \(a = 2\). Then \(a^2 = 4\) is divisible by \(m = 4\), yet \(4 \nmid 2\). Hence the universal claim is false.
2. **Isolate the exact failing inference:** The first sentence (\(a^2 = mc\) for some integer \(c\)) correctly unpacks divisibility. The error is the second: “Since \(m\) divides the product \(a \cdot a\), \(m\) divides \(a\).” For prime \(m\), Euclid's lemma (a prime dividing a product divides at least one factor) justifies this; the Proposition above with \(k = 2\) also proves this square case directly from unique factorization. For unrestricted \(m\), the inference can fail: with \(m = 4\) and \(a = 2\), the two factors of \(2\) in \(4 = 2 \cdot 2\) come one from each copy of \(a\). Here the counterexample to the step coincides with that to the claim because the step is the whole argument; in a longer proof, give a separate counterexample to the failing step.
3. **Separate any repair from the verdict:** State and prove any repair as a separate result. Restricting to prime \(m\) gives the Proposition above with \(k = 2\). A sharper repair is a separate claim with its own proof.

**Remark.** For an integer \(m \ge 2\), the implication “\(m \mid a^2 \Rightarrow m \mid a\)” holds for every integer \(a\) if and only if \(m\) is square-free, that is, divisible by no square of a prime. (For \(m = 1\), the implication holds trivially.) *Proof.* Suppose that \(m\) is square-free, so that its prime factorization is \(m = p_1 \cdots p_t\) for distinct primes \(p_1, \dots, p_t\) (\(t \ge 1\)), and let \(a\) be an integer with \(m \mid a^2\). Each \(p_i\) divides \(m\), hence \(a^2\), and so divides \(a\) by the Proposition with \(k = 2\). If \(a = 0\), then \(m \mid a\). Otherwise \(|a| \ge 2\) (since \(p_1 \mid a\) rules out \(a = \pm 1\)); each \(p_i\) divides \(|a|\) and therefore, by uniqueness of prime factorization, occurs in the prime factorization of \(|a|\), and because the \(p_i\) are distinct, their product \(m\) divides \(|a|\), hence \(m \mid a\). Conversely, suppose that \(m\) is not square-free, say \(m = p^2 b\) for a prime \(p\) and a positive integer \(b\). Put \(a = pb\). Then \(a^2 = p^2 b^2 = mb\), so \(m \mid a^2\), but \(0 < pb < p^2 b = m\) because \(p \ge 2\), so \(m \nmid a\). ▪ This is a different argument from a single appeal to Euclid's lemma, which fails for composite square-free \(m\): \(6 \mid 2 \cdot 3\), yet \(6\) divides neither \(2\) nor \(3\).

## Sources and selective adaptation

The practices above adapt selected advice and mathematical habits from these works, alongside Branden's reader feedback on avoiding overly dense proofs; they are not quotations or a claim that Hamkins uniformly wrote to this exact level of detail. The source texts are not bundled with this skill.

- Joel David Hamkins, *Proof and the Art of Mathematics* (MIT Press, 2020):
  - Preface (pp. xiii–xv): open-prose human proofs versus machine-oriented formal proofs, conveying insight, and plain language alongside necessary formalism.
  - A Note to the Instructor (pp. xvii–xix): organizing around mathematical ideas rather than rigid proof-method boxes; understanding ideas rather than memorizing proofs.
  - A Note to the Student (pp. xxi–xxiii): theorem–proof format, explicit claims, formal vs. inline definitions, lemmas, and proving every corollary.
  - Mathematical Habits (indexed on pp. 201–202): stating claims explicitly and knowing what you are proving (Ch. 1, p. 7); trying to prove a stronger result and generalizing (Ch. 1, pp. 7–8); seeking multiple proofs, different proofs suggesting different generalizations, and proving a special case (Ch. 2, pp. 12–13); choosing variable names and defining technical terms precisely (Ch. 3, p. 24); understanding induction deeply as the impossibility of minimal counterexamples and using induction flexibly (Ch. 4, pp. 37–38); distinguishing sharply between example and proof (Ch. 4, p. 38); recognizing when you have a proof and using metaphor (Ch. 5, p. 55); criticism of literal “without words,” insightful diagrams, and diagram limitations (Ch. 6, pp. 58–59, 68); expressing key ideas several times in different ways and taking trivial and boundary cases seriously (Ch. 7, p. 89); considering an easier problem and building on results (Ch. 8, p. 98); eliminating clutter and looking for a better proof (Ch. 9, pp. 107–108); identifying and using invariants (Ch. 10, p. 117); naming key concepts, lawyerly precision with words, and understanding equivalence relations (Ch. 11, pp. 129–130); grasping the big picture (Ch. 12, p. 140); abstraction (Ch. 13, p. 160); respecting isomorphisms (Ch. 14, p. 171); writing with clarity and following sound mathematical writing conventions, including guiding descriptive words (Ch. 15, p. 185).
- Joel David Hamkins, *Proof and the Art of Mathematics: Examples and Extensions* (MIT Press, 2021):
  - Preface: iterative improvement, testing corner cases, and pushing solved ideas to natural extensions.
  - Ex. 1.5 (warming up with a concrete case before the general theorem), Ex. 1.9 (sentence-by-sentence proof critique with counterexamples to both the claim and the failing step), Ex. 1.11 (generalizing from special cases to the unifying criterion), Ch. 6 (adding words to visual proofs), Ch. 8 Ex. 8.3 & 8.7 (degenerate and boundary counterexamples), Ch. 11 Ex. 11.7 (unpacking dense notation in prose), and Ch. 14 (order invariants and non-isomorphism).

**Selective adaptation.** In the Preface to *Proof and the Art of Mathematics* (pp. xiv–xv), Hamkins describes his own style as somewhat less concerned with supplying every technical detail—particularly details a reader can easily provide or that would distract from the idea—and more concerned with conveying the essential idea, often by leading the reader through a series of smaller, plainly stated truths that together make the conclusion clear; he also supplies fuller detail or notation when clarity requires it. This skill adopts the emphasis on ideas and plainly stated intermediate claims and declines the omission. Under **Branden's governing preference and the reader feedback against overly dense proofs**, every load-bearing reason must be available to the intended reader: a detail that would distract from the main line moves to a clearly signposted lemma, verification paragraph, or appendix rather than disappearing. Explain prerequisites before use. Similarly, read Hamkins's “eliminate clutter” (Ch. 9, p. 107) as removing irrelevant remarks, so that every statement serves the argument—this skill separately omits abandoned search paths—never as deleting helpful orientation, intermediate milestones, or explanatory bridges. Finally, while exploring extensions and alternative proofs is valuable during discovery, keep any optional generalization or second proof clearly separated from the requested theorem unless the paper calls for it.
