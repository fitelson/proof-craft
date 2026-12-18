# Proof Craft — explanatory paper proofs

This is the canonical proof-writing reference, **shared by Claude and Codex**. Its primary artifact is a **human-readable proof in a paper**, rather than a formal certificate, solver log, or proof-assistant derivation. Edit substantive guidance here in the shared `proof-craft` repository.

**Governing user preference.** Err toward introductory, explanatory proofs and assume as little background as the reader needs to understand the argument. Explain its mathematical ideas, dependencies, and load-bearing steps; do not compress them merely because an expert could reconstruct them. **Avoid overly dense proofs:** give arguments a **fuller presentation** with room to breathe—paced stages, plain-language unpacking alongside formal precision, intermediate milestones, and explicit bridges—rather than packing several nontrivial moves or citations into one dense block.

**Sources and provenance.** The basic techniques and writing advice are drawn from **Chartrand, Polimeni & Zhang (CPZ), *Mathematical Proofs: A Transition to Advanced Mathematics*, fourth edition**, Pearson 2018, especially Chapters 0 and 2–8. The introductory default, professional “we” voice, and stronger rule against replacing justification with “clearly” are Branden's conventions. Research qualifications and explicitly labelled extensions go beyond those chapters. The optional [finite-reduction reference](references/finite-reductions.md) separates specialized material from the core paper-proof workflow. Textbook fidelity does not override logical correctness.

The exposition guidance in §0 and inline-cited entries elsewhere also adapt selected practices from **Paul R. Halmos, *How to Write Mathematics*** and his books, and from **Joel David Hamkins, *Proof and the Art of Mathematics* (MIT Press, 2020)** and ***Proof and the Art of Mathematics: Examples and Extensions* (MIT Press, 2021)**. The [Halmos exposition reference](references/halmos-exposition.md) and the [Hamkins exposition and habits reference](references/hamkins-exposition.md) give source distinctions, detailed guidance, and annotated examples (original for Halmos; adapted from exercises in *Examples and Extensions* for Hamkins). Branden's introductory and fuller-presentation default governs both adaptations; neither author's stylistic opinions nor willingness to omit details an expert could supply override explanatory completeness or logical correctness.

## Quick Workflow (skim layer)

A workflow for writing and reviewing explanatory proofs. The **Full Reference** supplies the templates, examples, and qualifications behind each step.

1. **Parse the statement.** Fix domains, quantifier order, hypotheses, and the conclusion. Normalize an implication to “If P, then Q.” A biconditional requires both directions. Identify the ambient logic. On a prove-or-disprove task, investigate before presenting a verdict; state a precise gap if it remains unresolved. (§1)
2. **Identify the minimal background.** Introduce unfamiliar definitions and supporting facts before using them. Explain the part the reader needs, prove elementary supporting facts when helpful, and state and check invoked theorems' hypotheses. Use a short prerequisites paragraph when several dependencies need orientation; otherwise explain them at the point of use. (§0)
3. **Explain the idea and select a method.** For a nonroutine proof, give a short *Idea* or *Strategy* paragraph explaining the organizing insight and why the method fits. Direct proof, contraposition, cases, contradiction, induction, witnesses, and counterexamples are options, not an exhaustive list or compulsory search order. Give a one-sentence roadmap for a multipart proof. (§1–§2)
4. **Draft with connective tissue and breathing room.** Introduce arbitrary objects and witnesses with their types, and insert guiding descriptive words around symbols. Use definitions or proved characterizations and explain their application. Unpack layered notation in prose before computing with it. Pace long arguments into clear stages with intermediate milestones instead of stacking several inferences into one dense clause. State the target before manipulating expressions, distinguish established facts from temporary assumptions, and show how each load-bearing step follows. Use readable aligned displays for long calculations, and pair any diagram with verbal explanation. (§0, §2–§4)
5. **Separate discovery from presentation.** Keep dead ends and incidental search algebra out of the finished proof. Explain how a construction was found when that helps the reader understand why it works. (§1, §5)
6. **Review correctness and exposition separately.** Check quantifiers, domains, inference directions, assumption scopes, case coverage, and induction boundaries. Then ask whether the reader can understand the idea and follow the argument without supplying hidden background. A valid proof can need clearer explanation; a preferred layout is not a condition of validity. Supply missing justification rather than merely deleting “clearly.” (§6)

**Style essentials.** Prefer a professional **“we”** voice. Prefer words to unexplained logical shorthand in ordinary prose; retain precise formulas when discussing logic and explain the notation. Use unambiguous quantifiers and conventional notation. WLOG requires a justified reduction, often symmetry. One verified counterexample suffices for a simple disproof; a useful or requested repair belongs afterwards in a separately labelled Remark or Result.

---

## Full Reference — detailed

Proofs must be **explanatory and rigorous**: explicit definitions, named quantities, exact arithmetic when relevant, worked derivations of key identities, and no hidden load-bearing inference. Branden's convention is to supply reasons instead of using “clearly,” “obviously,” or “it is easy to see” to stand in for them. CPZ advises caution with such expressions (§0.6, p. 10); the stronger convention is a user preference, not a quotation of the book's rule.

The governing principle is to make the reasoning intelligible to others, not just to its author (CPZ Chapter 0). Calibrate toward a reader new to the particular topic. Naming an advanced result need not give that reader the idea of the proof; explain the needed content and why it applies.

## 0. The reader's understanding

Identify what the paper has already defined or established and what the next proof newly requires. Introduce a needed definition or auxiliary fact before its first load-bearing use. If several prerequisites interact, orient the reader in a short paragraph; a separate exhaustive list is not required for every proof.

For a nonroutine result, explain the organizing idea before carrying it out. In proving that an odd integer's square is one more than a multiple of eight, for example, a useful idea is to obtain a product of consecutive integers: one of them is even. The algebra then has a purpose the reader can recognize. A suitable residue split is another route; explain the classification that makes its cases exhaustive.

Keep the target visible. Explain why a lemma is being introduced, what a construction is designed to accomplish, and how the final expression meets the goal. For long arguments, use intermediate claims and briefly recall their roles. In a logic paper, distinguish a proof about the system from a derivation within it, and explain unfamiliar notation.

When citing a theorem, state the relevant part and verify its hypotheses. A citation supplies authority and provenance; the paper still needs the explanation required to follow its application. Give a short proof of an elementary supporting fact when it is unfamiliar to the intended reader. Explanatory detail should reveal the mathematics, not repeat a formula without saying what it accomplishes.

Use Halmos as a model for mathematical exposition: natural, precise prose; motivation that reveals why definitions and constructions are useful; and notation introduced for a recognizable purpose. Explain the choice that makes the proof work, then carry out its verification. Aim for a reader new to the particular topic, and retain the prerequisites and intermediate reasons that reader needs. Apply these practices while preserving the paper's established voice and notation. For a Halmos request or a substantial exposition revision, read the [detailed guidance and annotated examples](references/halmos-exposition.md).

**Avoid overly dense proofs (fuller presentation).** Reader feedback consistently flags mathematically valid proofs that are nevertheless too dense—compressing multiple inferences, definitions, or citations into a single sentence or wall of notation. Give proofs a fuller presentation without adding filler or irrelevant detours:
- **Pace each logical move.** Give each nontrivial step or stage its own clear sentence or paragraph, name intermediate milestones (or factor out helping lemmas), and briefly summarize what a long stage just established before moving on. Do not stack several justifications or lemmas into one compressed clause without explaining what each contributes. Hamkins's aim of leading the reader through a series of smaller, plainly stated truths (Preface, p. xiv) is the model; a detail that would interrupt the main line moves to a lemma or a separate verification paragraph rather than disappearing.
- **Say key ideas in more than one way.** Following Hamkins (*Proof and the Art of Mathematics*, Ch. 7, p. 89), explain a substantial idea or construction in plain, intuitive words first, then carry it out in precise mathematical form, and tie the outcome back to the goal. The second treatment must add something—precision, detail, or a link to the goal. This differs from repetition for reinforcement alone, which Halmos advises against (*How to Write Mathematics*, §12). Identify a recap as a recap, preserve deliberate parallel wording that brings a difference between definitions or results into view, and remove repetition that adds neither a reason nor orientation.
- **Unpack dense notation and insert guiding type-nouns.** When notation layers subscripts, iterated constructions, or quotient operations, read it aloud in prose before manipulating it (*Examples and Extensions*, Ex. 11.7). Use guiding descriptive words that name object types—“the function g is injective on the set A” rather than bare “g is injective on A”—and separate adjacent formulas with words rather than punctuation alone (*Proof and the Art*, Ch. 15, p. 185).
- **Warm up with a concrete case when abstraction is high.** Before a heavily parameterized or abstract general proof, a short, clearly labelled concrete warm-up can expose the engine with one fewer layer of abstraction (*Examples and Extensions*, Ex. 1.5)—even when the concrete case later follows as a corollary. A warm-up may be an illustrative remark or a fully proved special case stated as its own result (as in Ex. 1.5); either way, keep it strictly separate from the general proof.
- **Distinguish helpful fullness from clutter.** Removing irrelevant remarks (“eliminate clutter,” Hamkins, Ch. 9, p. 107) and abandoned dead ends improves clarity; stripping out orientation, unpacked steps, or bridges makes a proof harder to read. For fuller guidance and before/after examples, consult the [Hamkins exposition and habits reference](references/hamkins-exposition.md).
- **Density check (drafting and reviewing).** At each substantial transition, ask whether the intended reader can identify the current goal, the fact or hypothesis being used, and what has just been established. Warning signs include a sentence making several nontrivial inferences, a clause relying on several citations or hypotheses without saying what each contributes, a symbol used in a load-bearing step before its role is stated, a consequential display never read back to the goal, and a new stage begun without saying what the previous one established. Where the answer is unclear, split the stacked inference, explain each citation's contribution, introduce the symbol's role, or read the display back to the goal. Keep related steps together when their connection is evident to this reader. Fullness is not padding: do not transcribe routine algebra line by line in prose, add announcements that carry no content, or place side remarks and optional generalizations inside the proof. Remove material that supplies neither a reason nor orientation.

These are the user's introductory defaults, informed by CPZ §§0.3–0.7 and Chapter 7, the selective Halmos and Hamkins adaptations above, and reader feedback favoring fuller presentations. They are exposition standards, not claims that every differently organized proof is logically invalid.

---

## 1. Before you write — settle the math, fix the logical form

**Settle the mathematics before you write a word (Ch. 0).** Polished prose cannot rescue an argument you do not yet have. Work out the proof, the examples, and the key identities *first*, on scratch; only then compose. Expect to **write in spirals**: mid-draft you will often discover you need an earlier definition or a helping lemma — insert it, then **re-read from the top** so the inserted material is integrated, not bolted on.

Run a **pre-flight checklist** (Ch. 7.1) before choosing any technique:

- Do you **understand the statement** exactly? Check its wording before choosing a technique.
- Do you know the **definition of every concept named** in it? If shaky, review first.
- What **known results/properties** may you cite? What are you **permitted to assume**?
- **Use explicit theorem–proof discipline.** Formulate a clear, declarative theorem, proposition, or lemma statement before proving it, rather than starting a proof straight from an imperative prompt (“Prove that…”) where the exact claim can drift (Hamkins, *Proof and the Art*, Note to the Student, pp. xxi–xxiii; Ch. 1, p. 7).
- **Answer the actual task.** Establish the requested statement rather than replace it with a converse, a restricted-domain claim, or a repaired result. A valid stronger result can establish the requested claim—and aiming for a cleaner stronger statement sometimes removes a distracting hypothesis (Hamkins, Ch. 1, p. 7); explain that implication and avoid unnecessary work. A family of witnesses also proves existence, although one witness may be clearer. Keep a useful strengthening, generalization, or repair separate from the main answer.

**Normalize the form.** Reword an implication into **"If P, then Q"** so you can cleanly identify hypothesis (P) and conclusion (Q): *"It is often easier to deal with an implication when expressed in an 'if, then' form."* Implications arrive disguised — "Q if P", "P only if Q", "P is sufficient for Q", "Q is necessary for P", "every X is Y", "whenever X, Y" — normalize before deciding anything.

**Let the wording pick the technique:**

| Wording / form | Default technique |
|---|---|
| "if P then Q" (default) | **direct** — try this first |
| direct stalls; assuming ¬Q is more informative | **contrapositive** |
| "if and only if", "necessary and sufficient" | **two implications** |
| "there is no…", "X cannot be written…", "is irrational" | **contradiction** |
| "for every positive integer n…" | **induction** |
| "there exists x…" | **exhibit a witness** |
| x ∈ S too weak; behavior depends on parity/residue/sign | **cases** |
| a universal you suspect is false | **counterexample** |

Direct proof is useful when the hypothesis gives enough information to reach the conclusion. Choose the clearest suitable method. CPZ §5.3 treats the preference for direct proof as a general guideline, not a hard rule; Hamkins (Note to the Instructor, pp. xvii–xviii) further treats proof methods as tools arising within the mathematics rather than as rigid categories. When revising, consider whether a different proof exposes the idea more cleanly or suggests a natural generalization (Hamkins, Ch. 2, pp. 12–13; Ch. 9, p. 108). A brief announcement of the chosen method can orient the introductory reader.

**Quantifier discipline (Ch. 2.10–2.11).** Fix domains and distinguish an open sentence from an assertion with assigned or quantified variables. In ∀x∃y, the witness y may depend on x; in ∃y∀x, one witness serves every x. Mixed quantifiers do not commute **in general**. Same-type quantifiers commute when their domains and meanings are fixed; do not silently change dependencies.

**Ambient logic.** These templates use classical mathematical reasoning unless specified otherwise. A metatheoretic proof about a nonclassical system may use classical reasoning; a derivation inside that system must use its own rules. Intuitionistic logic does not generally validate double-negation elimination or the converse use of contraposition. Identify the theory's axioms and permitted results before invoking them.

**Separate discovery from presentation.** Work out the argument before polishing it. Present a short **Idea** or **Strategy** paragraph for a nonroutine proof, explaining the successful organizing idea; use **Strategy** rather than **Proof Strategy** while the truth value is unresolved. Incidental dead ends need not appear in the paper. Retain the explanation of how a witness was found when it clarifies why the construction works.

---

## 2. The proof-technique toolbox

Each entry: when to reach for it, and a reusable skeleton. Begin every proof with the keyword **Proof** and end with the **tombstone box ▪** (the current standard; the older convention is **Q.E.D.**, *quod erat demonstrandum*). Reaching the box should coincide with the reader being convinced.

### Trivial and vacuous proofs (Ch. 3.1)
For “If P, then Q”: if **Q holds independently of P**, establish Q; this is a **trivial implication proof**, although establishing Q may itself be difficult. If **P fails throughout the domain**, show that impossibility unless it is already established, and explain that no instance has P true and Q false. This is a **vacuous proof** (CPZ §3.1, p. 84). For a real x, for example, x² cannot be negative, so an implication with hypothesis x² < 0 is vacuously true; the reason the hypothesis cannot hold is part of the explanation. Result 3.6 (pp. 87–88) replaces an unnecessary algebraic expansion. An unused hypothesis does not invalidate a proof.

### Direct proof (the default)
*When:* assuming P(x) hands you a concrete object (e.g. n = 2k+1) you can manipulate toward Q(x).
```
Proof. Let x ∈ S, and assume that P(x).
Then x = 2k + 1 for some integer k.    ← unpack the definition AND declare the new symbol's type
[algebra toward the defining form of Q]
= 2(…) + 1.
Since (…) is an integer, Q(x).  ▪
```
- Pick an **arbitrary** x, never a specific value.
- **Explain the type of each symbol on first use** — for example, “for some integer k.” Its role and domain must be available to the reader.
- Once P is assumed, refer back with **"Since…"** / **"Because…"** to make its established status clear (CPZ Result 3.4). A redundant conditional may obscure that status; its wording alone does not establish logical invalidity.
- A domain declaration “Let x ∈ ℤ” remains in force throughout its scope. Remind the reader of it when that helps explain a later step.

### Proof by contrapositive
*When:* assuming P gives a messy object but assuming ¬Q gives a clean one — "allows us to work with x initially rather than the more complicated expression 5x−7."
```
Proof. Assume that ¬Q(x).        ← state concretely: ¬("x is odd") → "x is even"
[derive ¬P(x)]
Since …, ¬P(x).  ▪
```
- A contrapositive proof **is literally a direct proof of (¬Q ⇒ ¬P)**. Negate Q correctly (every integer is even or odd, so ¬odd = even).
- In classical logic, P⇒Q and ¬Q⇒¬P are equivalent. A proof of one establishes the other's truth, but does not **by itself** establish the converse Q⇒P or inverse ¬P⇒¬Q (Example 3.19).
- A brief announcement such as “We prove the contrapositive,” with a closing explanation of its relation to the goal, can help the introductory reader. CPZ Result 3.11 (p. 91) supplies such an announcement; Result 4.21 (p. 119) calls one unnecessary, not wrong. This guide's stronger explanatory preference is the user's convention.

### Proof by cases
*When:* each x ∈ S has one of several properties (even/odd; <0,=0,>0; residue mod n; membership in A,B,C). "Same/opposite parity" and absolute value (a definition by cases) are strong signals.
```
Proof. We consider [N] cases.
Case 1. [concrete subhypothesis]. Then …
Case 2. […]. Then …
[for set conclusions, a synthesizing closing sentence] ▪
```
- Cases must be **exhaustive** — tie the split to a stated classification ("every integer is 3q, 3q+1, or 3q+2") so no case is silently dropped.
- Keep each element arbitrary **within the case's stated domain**. A singleton case is handled by its specified value; the error is using an example to stand for a larger class (Problem 3.20).
- Use distinct names for independent objects simultaneously in scope. Reusing one k for m=2k and n=2k+1 imposes n=m+1 (Problem 3.21). A locally scoped name may be reused in separate cases without relating their witnesses.
- Nest with **Subcase 3.1, 3.2** when a case splits.

### Without loss of generality (WLOG)
*When:* a proved reduction lets a representative case cover all instances. Symmetry under relabelling is a common example; a justified scaling, translation, or normalization can also work.
```
Without loss of generality, assume that [representative case].
[prove that single case]
```
- Explain the reduction and how the conclusion transfers back. A homogeneous inequality in positive a,b may be reduced to a+b=1 by scaling and then scaling back. Mere resemblance between cases is insufficient; do not hide a missing case under WLOG.

### Proof by contradiction
*When:* negative-sounding results ("there is no…", "cannot be written as…", "is irrational"), or when direct/contrapositive give nothing concrete to push forward. This is a useful heuristic, not a requirement for such results.
```
Proof. Assume, to the contrary, that [¬R, stated concretely].
[introduce symbols for any asserted objects — "say r"]
[derive a statement contradicting a hypothesis / definition / axiom / known theorem]
…, which is a contradiction.  ▪
```
- For "∀x∈S, P(x)⇒Q(x)", the contrary is **"there exists x∈S with P(x) true and Q(x) false"** — i.e. assume a counterexample exists. Check the negation of the whole statement carefully (§6).
- Figure 5.2 (p. 139) gives three common assumption-and-goal patterns: direct proof, contraposition, and contradiction. They are not the only proof methods. Assuming Q or ¬P **alone** does not establish P⇒Q, but either may occur within a legitimate subsidiary argument or exhaustive case split. Track which assumptions remain in force and which are rejected or discharged. Trivial and vacuous proofs and applications of known theorems are also available.
- **State the contradiction explicitly** if the reader might not see it: *"If we think that the reader may not see this, then… we should specifically state (in the proof) what the contradiction is."*
- **Don't over-engineer:** if a clean direct proof exists, a contradiction wrapper just hides it (Result 5.12 used contradiction only for practice).

### Existence proof — constructive
*When:* "there exists x∈S such that R(x)" and you can produce an explicit witness. Existence is settled the moment one valid example is exhibited and verified.
```
Proof. Let a = [explicit value] (and b = …).
Then [verify R by direct computation].
… has the desired property.  ▪
```
- One displayed and verified witness suffices. A family also proves existence, but may obscure a simpler explanation; give it when the broader task calls for it (Example 7.12, p. 191).
- Logically, a displayed and verified witness suffices: you are **not required to derive** it, and CPZ remarks that the proof presented of Result 5.20 "is longer than necessary." For the introductory reader, however, explain the condition the witness is designed to satisfy when the choice would otherwise look arbitrary—in a Strategy paragraph, or inside the proof immediately before the choice, as in the Halmos ε–δ example—while omitting incidental search history.

### Existence proof — non-constructive
*When:* a theorem or an argument establishes existence without identifying a particular witness. This does not mean that an explicit witness cannot be found. A case argument may guarantee existence without deciding which candidate works (CPZ Result 5.21, pp. 142–143).
```
Proof. Let f(x) = …. [verify the invoked theorem's hypotheses — continuity, sign change, odd degree]
By [Named Theorem, e.g. the Intermediate Value Theorem], there exists c ∈ (a,b) with …  ▪
```
- Explain what guarantees existence and what the argument leaves unspecified. For an application of the Intermediate Value Theorem giving a root in (a,b), require a<b, continuity on [a,b], and opposite strict signs at the endpoints. Odd degree alone guarantees some real root, not a root in an arbitrarily chosen interval. Cite the enabling theorem actually used and explain its relevant content.

### Biconditional (iff)
*When:* "P if and only if Q", "P is necessary and sufficient for Q", or establishing a **characterization**. P⇔Q ≡ (P⇒Q) ∧ (Q⇒P).
```
Proof. There are two implications to prove.
Assume first that P. … Hence Q.
[Choose one of the converse methods below.]
… This establishes both directions.  ▪
```
- Establish **both directions** and explain how they have been covered. A single argument may establish both; that is not a defect.
- **Mix techniques freely** — direct for one half, contrapositive for the other.
- **Direct converse:** “For the converse, we give a direct proof. Assume that Q. [Derive P.] Hence P, which proves that Q implies P.”
- **Converse by contraposition:** “For the converse, we prove the contrapositive. Assume that ¬P. [Derive ¬Q.] Thus ¬P implies ¬Q, which establishes the converse because an implication and its contrapositive are equivalent.” The target is **¬Q**, not P.
- **Converse by contradiction:** “For the converse, assume that Q, and suppose, to the contrary, that ¬P. [Derive a contradiction, identifying the conflicting statements and their reasons.] This contradiction rejects the temporary supposition ¬P; hence P. Thus P holds whenever Q does.” Keep Q and the theorem's hypotheses in force while rejecting the temporary supposition.
- These are alternatives, not three compulsory arguments. A justified proof of P from the background alone also establishes Q⇒P, including when P is obtained by contradiction. **Do not reject a completed proof merely because it starts with ¬P and concludes P**: inspect its reasoning and the assumptions used. Prefer a clearer direct presentation when available; unnecessary indirection is not invalidity.
- **Cases and equivalence chains are valid alternatives.** A case proof establishing P⇒Q and ¬P⇒¬Q establishes the biconditional in classical logic. Explain the bridge: the second part shows that Q cannot hold when P fails, so Q implies P. CPZ Example 7.13 (pp. 191–192) contains this valid reasoning despite the book's adverse logical judgment. A missing bridge for the intended reader is an explanatory gap, not a logical error caused by case labels.
- A **characterization** is a *proved* equivalent condition; a **definition** stipulates meaning. Explain which role an equivalence plays. Definitions may legitimately use “if and only if”; that wording alone does not make a definition a theorem requiring proof.

### Disproof by counterexample (refuting a universal)
*When:* "for all x∈S, R(x)" is false. ¬(∀x, R(x)) ≡ ∃x, ¬R(x), so one false instance suffices.
```
For x = [value], R(x) is false because ….  Thus x = [value] is a counterexample; the statement is false.
```
- One verified counterexample completes a simple disproof. A useful or requested repair may follow in a separately labelled Remark or Result, with its own proof; it must not replace the verdict on the original statement.
- If R(x) is an implication P(x)⇒Q(x), the witness must make **P true and Q false** (a false hypothesis proves nothing).
- **Don't swap hypothesis and target.** "Every even integer is a sum of three distinct even integers" does **not** mean "a sum of three distinct even integers is even" (Example 8.12) — you start *from* an arbitrary even integer and must *find* the three. Read which side is the given and which is the existential target before testing anything.

### Disproof of an existential (the dual — needs a universal argument)
*When:* "there exists x∈S, R(x)" is false. ¬(∃x, R(x)) ≡ ∀x, ¬R(x).
```
We show that for every x ∈ S, ¬R(x).
[general / by-cases argument covering ALL x — e.g. substitute n=2k and n=2k+1]
Hence no such x exists.
```
- **A single example proves nothing here.** This is the dual of the universal case — *"disproving a quantified statement of the type ∃x∈S, R(x) requires a totally different approach."*

### Induction (weak / ordinary)
*When:* "for every integer n ≥ m, P(n)" where P(k+1) follows from **P(k) alone**.
```
Proof. We proceed by induction.
[Basis] Since [verify P(m) by computation], the statement holds for n = m.
[Hypothesis] Assume that [P(k) written out], where k is an [arbitrary] integer, k ≥ m.
[Goal] We show that [P(k+1), fully substituted AND pre-simplified].
[Step] Observe that … [peel the (k+1)-th term, substitute the hypothesis, reach the target] …, as desired.
By the Principle of Mathematical Induction, [full original claim] for every integer n ≥ m.  ▪
```
- **Name the technique in sentence one** — "this alerts the reader of what to expect."
- **State the hypothesis for ONE arbitrary k**, never "for every k" — that is assuming what you're proving (circularity).
- **Write out the target P(k+1) explicitly and pre-simplified** before manipulating; the simplified form tells you what should and should *not* survive your algebra.
- **Always verify the basis** — a valid inductive step with a false base proves nothing (Example 8.14: n²+5n is odd has a true inductive step but is false at n=1).
- **Beware a step that silently assumes overlap.** The "all real numbers in a set are equal" fallacy (Exercise 7.42) passes from k to k+1 only by assuming two k-element subsets share an element — which fails at k+1=2. Any step that quietly assumes two instances of the hypothesis interact must hold at the *smallest* k+1, not just large ones.
- Prove the **stated range**. Use small cases to decide what statement to claim; a true early instance need not begin a true tail (CPZ p. 163). Choose a base or finite base block from which the justified step reaches every required index. If the claim is false below m, state the restricted claim n≥m explicitly. If a step requires k above the base, handle the boundary cases separately.
- *"Many mistakes in these proofs are due to algebra errors."* Use a least common denominator; **factor before multiplying out**.

### Induction (strong)
*When:* earlier instances **P(m),…,P(k) together** suffice, with the starting index m fixed by the claim. This is useful for recurrences that reach back more than one term and for prime-factorization arguments.
```
Proof. We use the Strong Principle of Mathematical Induction.
[Basis] Verify P(m), or the finite initial block needed by the step.
[Hypothesis] For an arbitrary integer k ≥ m, assume that P(i) holds for every integer i with m ≤ i ≤ k.
[Step] [dispatch small k from initial values; then, once the recurrence is in force, substitute the hypothesis for ALL needed earlier terms]
By the Strong Principle of Mathematical Induction, [claim] for every integer n ≥ m.  ▪
```
- Confirm the **recurrence is actually in force** (aₙ=2aₙ₋₁−aₙ₋₂ holds only for n≥3, so check k+1≥3, handling k=1 separately).
- *"Any result that can be proved by the Principle of Mathematical Induction can also be proved by the Strong Principle."*

### Proof by minimum counterexample
*When:* "for every positive integer n, P(n)" when induction is awkward — especially when the inductive step would need an auxiliary lemma you'd rather avoid. It is contradiction powered by Well-Ordering.
```
Proof. Assume, to the contrary, that there are positive integers n with ¬P(n).
By the Well-Ordering Principle, there is a smallest such; denote it m.
[so ¬P(m), while P(n) holds for every n with 1 ≤ n < m]
[bound m: establish m ≥ L; choose 1 ≤ c ≤ L−1 and put k=m−c, so 1 ≤ k < m and P(k) holds]
[compute the m-expression, substitute P(k), reach P(m)] …, which produces a contradiction.  ▪
```
- Prove a lower bound before shifting the minimum counterexample. If m≥L and the claim begins at 1, choose a positive shift **1≤c≤L−1** so that 1≤m−c<m. For a claim starting at n₀, check **n₀≤m−c<m**. For 6 | (n³−n), establishing m≥3 permits c=2 and k=m−2≥1 (CPZ Result 6.24, pp. 175–176). Explain why the earlier instance P(k) is available; the shift is not just an algebraic convenience.
- **Unifying principle (in classical reasoning):** ordinary induction, strong induction, and minimum-counterexample arguments all express the impossibility of a minimal counterexample (Hamkins, *Proof and the Art*, Ch. 4, p. 37). Choose whichever valid form fits the argument most naturally rather than forcing a rigid template.

### Invariants and structural preservation (impossibility & non-isomorphism)
*When:* proving that one configuration cannot be transformed into another by allowed operations (Hamkins, *Proof and the Art*, Ch. 10, p. 117), or that two structures (orders, graphs, groups, spaces) are not isomorphic (identify the structure an isomorphism must preserve: "Respect isomorphisms," Ch. 14, p. 171; for an order example, *Examples and Extensions*, Ex. 14.11).
```
1. Choose a candidate invariant I: a number, parity, or structural property of a whole configuration or structure, or a value attached to each element (for example, the number of elements at or below it in an order).
2. Transformations: prove that each allowed step preserves I, then explain why I persists along every finite sequence of steps (a short iteration or induction argument).
   Isomorphisms: prove that every isomorphism preserves the whole-structure invariant, or carries each element's value to the value at its image.
3. Compute I on the two objects and show that they disagree. For an element-level invariant, exhibit a value attained in one structure but not the other, or show that the numbers (more generally, cardinalities) of elements attaining some value differ.
4. Conclude that no finite sequence of allowed steps transforms the first configuration into the second, or that no isomorphism exists between the two structures.
```
- Do not skip step 2: explain *why* the invariant is preserved before evaluating it. An invariant mismatch rules out the proposed relation. To infer the relation from agreement on an invariant, prove separately that agreement is sufficient (as for a complete invariant).

### Diagrams and visual arguments
*When:* a geometric, combinatorial, order-theoretic, or graph-theoretic idea is much clearer visually.
- Pair every insightful diagram with clear verbal explanation—do not treat a figure's unexplained obscurity, or a literal ban on words, as a virtue (Hamkins, *Proof and the Art*, Ch. 6, §6.3, pp. 58–59). When a figure carries a step, name in the text or caption the exact feature doing the work and explain why it covers every stated case; verbal justification remains the default.
- **Check diagram generality:** verify that a particular drawing does not smuggle in an unproved special-case assumption (such as an intersection point lying inside a figure when it could lie outside; Hamkins, Ch. 6, p. 68). A figure illustrates and clarifies an argument; it does not replace general justification.

### Uniqueness
*When:* at most one element has property P (usually paired with existence for "there exists a unique…").
```
Suppose a and b both have property P. [use each against the other] Therefore a = b.   (direct)
— or — Assume, to the contrary, that a and b are DISTINCT with property P. [derive a = b] contradiction.
```

### Finite arguments and computations in a paper
Explain the mathematical reduction before presenting its finite checks: what must be covered, why those cases suffice, and how each computed result supports the conclusion. State its hypotheses, account for boundary cases that the argument actually uses, and justify compression by symmetry or another proved reduction. Useful small tables and explicit calculations can make the reasoning inspectable by a human reader.

A solver's success message, a checksum, or a formal certificate does not replace that explanation. Preserve existing supporting evidence and its provenance when revising a paper. Detailed coverage and convex-cone qualifications are in the optional [finite-reduction reference](references/finite-reductions.md); this skill imposes no universal independent-machine-check workflow.

### Structural induction and induction on derivations (research extension)
These templates extend the basic CPZ Chapters 3–8 toolbox. Choose the induction object from the statement. For a property of formulas, state the syntax's formation rules and prove the property for each atomic form and constructor, assuming it for the immediate subformulas. Explain why these rules generate every formula. Generalize the hypothesis over worlds, assignments, or other parameters when recursive steps change them.

For soundness of a derivation system, induction is normally on derivations or their length: verify each axiom and show that every inference rule preserves the required semantic property using the hypotheses for its premises. State the system and ambient metatheory. Do not prescribe formula induction for an unspecified “soundness lemma.”

For a finite line derivation, ordinary induction can use the strengthened statement that every line in the current prefix is true under a valuation satisfying the premises. All earlier rule premises are then covered by the hypothesis. Strong induction on individual line numbers is another option, not a necessity.

---

## 3. Prose and notation conventions

**Voice and openers/closers.** Prefer a professional **“we”** voice. Useful openers include *Assume that…, Let n be…, Suppose that…, Assume, to the contrary, that…, For the converse, assume that…*. Vary conclusion-openers when natural: *Therefore, Thus, Hence, Consequently, So, It follows that*. For a divisibility argument using its definition, a useful closer is **“Since [cofactor] is an integer, [conclusion].”** These are presentation conventions, not validity tests.

**Naming results by kind:**
- **Theorem** — significant; especially results reused later. Used sparingly.
- **Result / Proposition** — the default illustrative claim.
- **Lemma** — a "helping result" (German *Hilfssatz*); justified purely by its usefulness in proving something else. Factor one out to keep the main proof clean, then cite it by name ("By Lemma 3.13, …").
- **Corollary** — deduced quickly from an earlier result. Give every corollary its own explicit proof, even if it is only a sentence or two explaining how the earlier theorem applies (Hamkins, Note to the Student, p. xxii).
- **Axiom** — an accepted starting assumption of the specified theory.

Capitalize named results and their numbers: *Theorem 1.15, Lemma 4.11, Result 3.14.*

**Connective words — exact meanings:**
- **"Since / Because P, …"** — P is *already established*; you are deriving from it. **Never "Since…, then…"** — that fuses a causal opener with a conditional closer. Use "If P, then Q" **or** "Since P, it follows that Q".
- After **assume / suppose**, keep the word **"that"**: "Assume *that* N is normal."
- **"Let"** introduces/names a new object ("Let x ∈ A").
- **"Note that / Observe that"** flags a fact about to be used.
- **WLOG** — for a justified reduction, including symmetry (above).
- **Avoid vague "any"** — ambiguous between "some" and "every"; write **"each"** or **"every"**.
- **"that" vs "which":** *that* = restrictive (no comma, essential); *which* = nonrestrictive (commas, parenthetical). Test: reads right as "which, by the way"? If not, use *that*. "Beware of wicked which's!"

**Symbols vs words:**
- **Never start a sentence with a symbol** — "The equation x²−6x+8=0 has…", not "x²−6x+8=0 has…".
- **Separate two symbols** (not in a list) with a word, not bare punctuation, so that adjacent expressions do not run together (CPZ §0.4, p. 7; Hamkins, *Proof and the Art*, Ch. 15, p. 185): "With the exception of a, the number b is…".
- **Insert guiding descriptive words (type-nouns)** so the reader does not have to recall every letter's role from memory: write *"the function g is injective on the set A"* rather than bare *"g is injective on A"* (Hamkins, *Proof and the Art*, Ch. 15, p. 185). When notation encodes nested operations (such as iterated quotients or indexed families), unpack its meaning in plain prose before computing with it (*Examples and Extensions*, Ex. 11.7).
- Prefer words to unexplained ⇒, ∀, ∃, or “s.t.” in ordinary running prose. **Retain logical notation when discussing logic**, stating a precise quantified claim, or displaying a derivation; explain unfamiliar notation (CPZ §0.4, p. 7). Caution with **i.e./e.g.** near math symbols.
- **Explain the type of every symbol on first use** (the rule modeled in the direct-proof skeleton). Unexplained symbols stall the reader.
- **Conventional symbols:** m,n often denote integers; A,B,S sets; f,g functions; a,b,x,y elements. Follow the paper's established notation and explain departures when helpful. These are contextual conventions, not restrictions on which mathematical objects a letter may denote.
- **Matching/consistent symbols:** paired names such as x = 2a, y = 2b can help readers follow parallel roles. Avoid unused names and unnecessary notation; a name used only once can still clarify a type, dependence, or relation. “Every bijective function has an inverse” needs no f unless naming the function helps the surrounding argument.
- **Repeat the variable** across a disjunction: "x = 2 *or x* = 3", not "x = 2 or 3".
- Small integers as **adjectives** → words ("exactly two roots"); as **values** → numerals ("integers less than 1,000,001").
- Many mathematicians **don't hyphenate "non-"**: nonempty, nonnegative, nonzero.

**Displayed steps (aligned-chain computation).** Put long calculations in a readable display, aligning relation signs and separating steps when this helps the reader see their reasons. A short chain can fit on one line; the number of equality signs is not a validity test. For example:
```
Since n = 2k+1,
    n³ + 3n² − n + 4 = (2k+1)³ + 3(2k+1)² − (2k+1) + 4
                     = …                 (expand)
                     = 2(4k³+12k²+8k+3) + 1,
```
then read the final form back to the goal ("so it has the form 2m+1 and is odd"). If a chain must break **in running text**, end the line **with** the operator (+, −, <, =), never start the next line with it. **Label** a display "(1)" only if you'll cite it later, and refer back by number rather than rewriting.

---

## 4. Domain templates

**Sets (element-chasing).** To prove **C ⊆ D**, let x be an arbitrary element of C, unpack its membership condition, and derive x∈D. Close by explaining that the arbitrariness of x gives the inclusion. For **C=D**, two labelled inclusions are a useful introductory default; a justified chain of membership equivalences or known set identities also works. A drawing can suggest the idea, but the argument must establish it. When a reverse inclusion is analogous, explain the symmetry or give its short argument if the introductory reader needs it. Recall the definitions used: A∩B requires membership in both sets; A−B requires membership in A and nonmembership in B; the complement is relative to the declared universe U.

**Cartesian products.** State up front: "an arbitrary element of A×B is (a,b) with a∈A, b∈B." Carry **both coordinates**: from "(x,y) ∉ B×C" you may *not* conclude y∉C alone — only "x∉B **or** y∉C"; combine with a separately known fact to isolate the coordinate you need.

**Divisibility / congruence.** For integers a,b, a | b means **b=a·c for an integer c**. For a positive integer modulus n, a≡b (mod n) means **n | (a−b)**. When using the definition directly, exhibit the factorization and explain why its cofactor is an integer. An established divisibility theorem may instead be invoked, with its relevant hypotheses and application explained.

To show 8 | (x²−1) for odd x, the residues x=4q+1 and x=4q+3 are one route (CPZ Result 4.6, pp. 107–108), not a necessity. Another starts with x=2q+1 and obtains x²−1=4q(q+1). Explain the auxiliary fact: if q is even it supplies a factor of two; if q is odd, q+1 is even. Thus q(q+1)=2r for an integer r, and x²−1=8r. Explain whichever prerequisite the chosen route uses.

**Inequalities / identities.** A forward proof from an established fact is often clearest for an introductory reader. To prove ⅓x²+¾y²≥xy for real x,y, explain the useful square: (2x−3y)²≥0. Expanding gives 4x²−12xy+9y²≥0; rearrange and divide by the positive number 12 to reach the target.

Backward reasoning is also valid when its inference direction is justified. For real x, x²+1≥2x is equivalent to (x−1)²≥0, so the nonnegativity of the square proves the goal. More generally, to reduce a goal G to H, justify **H⇒G**, say “It suffices to show H, because H implies G,” and then prove H. Equivalence is sufficient but not required. Merely deriving H from G and knowing H is not enough. When reversing scratch transformations, check their reverse implications and domains: division requires a nonzero divisor, negative multiplication reverses an inequality, and squaring may lose sign information.

**Relations and functions (CPZ Chapters 9–10; extended coverage).** For an equivalence relation, state the underlying set and check reflexivity, symmetry, and transitivity for arbitrary appropriate elements. For injectivity of f:A→B, take arbitrary a,b∈A with f(a)=f(b) and derive a=b. For surjectivity, start with an arbitrary y∈B and construct or otherwise establish x∈A with f(x)=y. A bijection needs both properties; do not exchange their quantifier patterns.

For **well-definedness**, check that the proposed rule supplies an allowed output for every allowed input. When inputs are classes or admit several representations, prove that the output is independent of the representative chosen: equivalent representatives must give the same prescribed output. Explain this obligation before proving it. CPZ Result 10.10 (p. 262) illustrates why the formula for a function is not enough without this check.

---

## 5. Disproof and testing — decide truth before committing

On a **prove-or-disprove** item, investigate before polishing the answer: test small and boundary cases, unpack definitions, and look for a proof or a counterexample. Present a short Strategy paragraph when the organizing idea helps the reader, without transcribing every abandoned attempt. State whether the claim is true, false, or still unresolved. For an unresolved claim, identify the precise remaining gap rather than forcing a verdict.

- **Take trivial, degenerate, and boundary cases seriously**, since that's where universals break and where hidden hypotheses surface (Hamkins, *Proof and the Art*, Ch. 7, p. 89). Check whether the definitions in play admit the empty set, n=0 or n=1, zero-area or disconnected figures, or single-element structures; some definitions exclude them (a group, for example, must be nonempty). When the definitions admit them, these are genuine instances that the claim must cover; when a hypothesis excludes them, they often show why that hypothesis is needed (*Examples and Extensions*, Ex. 8.3, 8.7). "A×C = B×C ⇒ A = B" is **false** (if C = ∅, both products are ∅ regardless of A,B); the fix is the hypothesis "C nonempty."
- **An unrestricted universal can be false solely because its stated domain is too large.** The remedy is to *restrict the domain* and prove the **restricted** statement — which is a **different** statement, not a reinterpretation of the original. Don't claim "∀x∈S, R(x)" is "true on a subset"; say the universal over S is false, and the universal over the smaller domain T⊆S is a separate true claim.
- **Read which side is hypothesis and which is target** before testing (the Example 8.12 trap, §2 counterexample entry).
- **Criticize flawed proofs sentence by sentence.** When diagnosing a purported proof, test the claim on small and boundary cases when useful; then walk through the argument to separate valid inferences from the exact invalid one. Distinguish a counterexample to the claim from a counterexample to a particular inference, and give the latter when it clarifies the error (Hamkins, *Examples and Extensions*, Ex. 1.9). For a task that asks only for a disproof, one verified counterexample to the claim suffices.
- If a small added hypothesis repairs a false statement and the task calls for that explanation, put the repaired claim in a separately labelled Remark or Result and prove it. For a request only to disprove, a verified counterexample suffices.
- Creating new results: ask "is the converse true? what if I swap two roles? for which parameter values does it hold?" and seek the **largest set making it true**. *"Today's theorem becomes tomorrow's corollary."*

---

## 6. Self-review checklist (Ch. 3.5 / 7.4)

Read your finished proof against every item. When **reviewing**, these are the standing failure modes to hunt:

**Logical soundness**
- [ ] **Every step justified**, no gaps; each invoked fact is one the reader already knows or you have proved/cited. *"Facts used within a proof should not come as a surprise to the reader."* Properties of even/odd integers must be verified before use.
- [ ] **Quantifiers handled** — arbitrary (not specific) elements for universals; domain fixed; mixed quantifiers in the intended order.
- [ ] **Negations correct in the ambient logic.** In classical reasoning, ¬(P∨Q) means ¬P∧¬Q, ¬(P⇒Q) means P∧¬Q, and ¬(P⇔Q) means (P∧¬Q)∨(Q∧¬P). Negate the whole quantified statement when assuming a counterexample.
- [ ] **Assumptions and goals match the chosen method.** Scope and reject temporary assumptions correctly. A valid reductio deriving P under temporary ¬P must not be rejected by its opening and endpoint alone. For the contrapositive of Q⇒P, derive ¬Q from ¬P.
- [ ] **Inference direction justified.** Forward steps follow from established premises; a backward goal reduction supplies a sufficient condition for the preceding goal. A justified equivalence chain is valid; deriving G⇒H and knowing H alone does not prove G (Example 7.11; Exercise 6.58).
- [ ] **Cases and reductions complete.** Explain exhaustiveness and any WLOG reduction. Verify induction bases and the smallest transition where a step is used. Exercise 7.42 (p. 198) concerns sets of real numbers; its false induction step assumes an overlap that fails for two-element sets.

**Hypotheses and target**
- [ ] **Every hypothesis used, or its non-use noted** — if the conclusion doesn't depend on a hypothesis, prefer the simpler/stronger argument (trivial/vacuous, §2) and consider restating (Result 3.6).
- [ ] **The requested claim is established.** A stronger result or witness family may be valid; explain its relation to the goal. A repaired or restricted claim must not masquerade as the original theorem. Keep optional extensions separate.
- [ ] **Symbols consistent and scoped.** Use independent names for independent objects simultaneously in scope. Explain domains and dependencies; reuse across separate local cases is permissible.

**Communication**
- [ ] **Reasons replace hand-waving.** On a load-bearing step, supply the missing justification rather than merely deleting “clearly,” “obviously,” or “it is easy to see.” If the reason is already present, do not duplicate it unnecessarily.
- [ ] **"Since"** (not "If") for established facts; **no unexplained symbol types**.
- [ ] **Contradiction stated explicitly** when nonobvious; **conclusion restated in words** at the close; **box ▪** terminates the proof.
- [ ] **Not overly dense — fuller presentation where needed.** Apply the §0 density check. Break stacked inferences, multi-citation clauses, and dense symbol blocks into paced stages with visible intermediate milestones. Explain key ideas and layered notation in plain language alongside formal precision, insert guiding type-nouns, pair any diagram with clear words, and include a brief clearly labelled concrete warm-up when high abstraction would otherwise obscure the mechanism.
- [ ] **The idea, method, and background are visible.** Give a short Idea/Strategy paragraph for a nonroutine proof and a one-sentence roadmap for a multipart proof, including a biconditional. Introduce unfamiliar prerequisites before use, or recall where the paper established them.
- [ ] **Revise.** The first correct proof is rarely the cleanest — reread for a simpler or more illuminating route (*"Easy reading is damned hard writing"*—Hawthorne, quoted in CPZ §0.2; compare Hamkins's habit "Look for a better proof," Ch. 9, p. 108). Remove irrelevant clutter without stripping out needed explanation or bridges. Prefer **citing an existing theorem** (with its hypotheses checked) to redoing error-prone computation inline (apply "x² odd iff x odd" twice rather than expanding (2y+1)⁴).

**Finite arguments, when relevant**
- [ ] **The human argument explains the reduction.** State its hypotheses, justify coverage and boundary treatment, and show what the calculations establish. Consult the optional finite-reduction reference when needed.
- [ ] **Supporting evidence remains traceable.** Preserve existing supplementary computations or verification artifacts when revising. Distinguish what they check from the mathematical reduction that makes them relevant.

**Review verdict**
- [ ] Identify each finding as an invalid inference, a missing justification, insufficient explanation for the intended reader (overly dense exposition belongs here), or a presentation preference. Explain the basis for each finding and give a repair where possible; a repair of exposition must preserve the valid reasoning and all load-bearing justifications. Do not label a valid case proof, equivalence chain, scoped contradiction proof, or stronger-result proof invalid merely because its layout differs from a preferred template.
- [ ] Assess the entire argument before treating an inaccurate or redundant closing sentence as a failure to prove the target. Identify a local misstatement precisely; it need not erase what the preceding reasoning already establishes.
