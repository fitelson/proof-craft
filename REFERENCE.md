# Proof Craft — canonical reference (single source of truth)

This is the canonical proof-writing reference, **shared by both Claude Code and Codex**. It is the single source of truth: edit proof-craft substance **only here** (`~/.claude/skills-src/proof-craft/REFERENCE.md`). Each tool's `proof-craft` skill is a thin wrapper that points at this file; the standing "do this for Branden" instruction lives in the memory `feedback_proof_writing.md`. Source: **Chartrand, Polimeni & Zhang, *Mathematical Proofs: A Transition to Advanced Mathematics* (4e)**, Pearson 2018, Chs. 0, 2–8.

## Quick Workflow (skim layer)

A five-step loop for every proof. The **Full Reference** below gives the detailed templates, skeletons, conventions, and checklist behind each step (section numbers in parentheses).

1. **Parse the statement before proving it.** Fix the domain of every variable and the order of quantifiers; rewrite to explicit form (`∀x∈S, P(x)⇒Q(x)`, `∃x∈S, P(x)`, `P⇔Q`). Normalize implications to **"If P, then Q"** to separate hypothesis from conclusion. A biconditional = two (usually different) implications. For "prove or disprove," decide the truth value first. (§1)
2. **Choose the technique from the logical shape.** direct (default) → contrapositive (when ¬Q is sharper than P) → cases (parity / sign / residue / partition) → contradiction (negative / impossibility / irrationality, or when a counterexample gives structure) → induction / strong / minimum-counterexample ("for every n ≥ m") → exhibit a **witness** ("there exists") → **counterexample** (to refute a universal). The only legal openings for `P⇒Q` are: assume P, assume ¬Q, or assume ∃ counterexample (P ∧ ¬Q). (§1–§2)
3. **Settle the math first, then draft with explicit connective tissue.** Introduce every arbitrary object and witness with its **type** ("Let x ∈ S"; "= 2k+1 for some integer k"); use definitions exactly before any convenient characterization; state the target form before manipulating; write **"Since…, it follows that…"** for established facts (never "If…" once a thing is assumed); put long algebra in displayed, sign-aligned chains. (§2–§4)
4. **Keep scratch work separate.** A *Strategy* block may precede the proof when the route isn't obvious; discovery algebra (how the witness was found) stays out of the finished proof unless it genuinely clarifies. (§1, §5)
5. **Audit before you stop** (full checklist §6): arbitrary stays arbitrary (no proving a universal by examples); no two distinct objects share a symbol; every symbol is typed; no step assumes the conclusion, reverses an implication, or proves only the converse/inverse; negations correct (De Morgan); quantifier order respected; **induction base step verified**; hidden-domain traps checked (denominators, roots, logs, inverse functions, empty sets, empty products); and **no "clearly / obviously / it is easy to see"** on any load-bearing step.

**Style essentials.** Professional **"we"** voice; words over logic shorthand (`∀∃⇒`) in finished prose; **"each/every,"** never vague "any"; conventional notation (integers `m, n, k`; sets `A, B, S`; functions `f, g`; elements `a, b, x, y`); **WLOG** only when cases are genuinely symmetric; one **counterexample** (makes P true, Q false) is the *entire* job of refuting a universal — do **not** also prove the corrected statement; after a false statement, consider whether a small added hypothesis repairs it, and state the repaired result only if useful.

---

## Full Reference — detailed

When you write or review a proof for the user, this is the standard. Proofs must be **explanatory and rigorous**: explicit definitions, named quantities, exact arithmetic, slow derivations of the key identities, and **no compressed hand-waves** on any step the result depends on. The banned words — "it is easy to see," "clearly," "obviously," "of course," "certainly" — get their own checklist item below; this is the user's central standard. Source for everything below: **Chartrand, Polimeni & Zhang, *Mathematical Proofs: A Transition to Advanced Mathematics* (4th ed.), Pearson 2018**, Chapters 0, 2–8.

The governing principle: *"The reasoning we use as we proceed from what we know to what we wish to show must be logical. It must make sense to others, not just to ourselves."* A correct-but-unreadable argument fails its one job — transferring conviction. *"A proof of a statement will be of no value if it can't be understood."* Calibrate the explanatory level **one notch broader than the nominal audience**: write so a competent peer, not only the resident expert, follows every step.

---

## 1. Before you write — settle the math, fix the logical form

**Settle the mathematics before you write a word (Ch. 0).** Polished prose cannot rescue an argument you do not yet have. Work out the proof, the examples, and the key identities *first*, on scratch; only then compose. Expect to **write in spirals**: mid-draft you will often discover you need an earlier definition or a helping lemma — insert it, then **re-read from the top** so the inserted material is integrated, not bolted on.

Run a **pre-flight checklist** (Ch. 7.1) before choosing any technique:

- Do you **understand the statement** exactly? (Most failed proofs trace to a misread statement, not a flawed technique.)
- Do you know the **definition of every concept named** in it? If shaky, review first.
- What **known results/properties** may you cite? What are you **permitted to assume**?
- **Prove exactly what is asked** — no more, no less. Proving a biconditional when only one implication was requested "makes it appear that its author is not aware of what is required" (Example 7.10). This rule recurs below (one witness not a family; one counterexample not the corrected statement); it is stated once here.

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

*"Typically, a direct proof is used when the assumption that P(x) is true provides us with sufficient information to show that Q(x) is true."* Switch only when direct proof stalls.

**Quantifier discipline (Ch. 2.10–2.11).** Fix the **domain** of every variable before asserting truth — an open sentence P(x) has no truth value until the domain S is named. **Order of mixed quantifiers is load-bearing:** ∀x∃y (y may depend on x) is strictly weaker than ∃y∀x (one y serves all x). Same-type quantifiers commute; unlike ones do not. Never silently swap them.

**Separate discovery from presentation.** Do scratch reasoning in an explicit **Strategy** block (use "Strategy" while the truth value is still unknown; "Proof Strategy" once you know it is a proof), then write a clean, self-contained **Proof**. A Strategy pass exposes dead ends cheaply *before* they pollute the proof: for Result 4.11 it catches that multiplying (a−b)(c−d)=(nx)(ny) "does not give us the desired conclusion" and finds the working move instead.

---

## 2. The proof-technique toolbox

Each entry: when to reach for it, and a reusable skeleton. Begin every proof with the keyword **Proof** and end with the **tombstone box ▪** (the current standard; the older convention is **Q.E.D.**, *quod erat demonstrandum*). Reaching the box should coincide with the reader being convinced.

### Trivial and vacuous proofs (Ch. 3.1)
For "If P, then Q": if **Q is true regardless of P**, the proof is **trivial** (just establish Q). If **P is false for every x in the domain**, the implication is **vacuously true** (nothing to do). Always ask first whether the hypothesis is even needed — Result 3.6 has a one-line trivial proof that beats a long case analysis. This connects to the §6 item "hypothesis unused → prefer the simpler argument."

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
- **Declare the type of every symbol you introduce, in the line that introduces it** — "for some integer k" is mandatory, not optional; an unexplained symbol type is the single most-cited notation pitfall (§3).
- Once P is assumed, refer back with **"Since…"** / **"Because…"**, never **"If…"** — P is now *known*, not supposed. (Writing "If n is odd" after assuming n odd is flagged incorrect, Result 3.4.)
- A domain declaration "Let x ∈ ℤ" is an **overriding assumption**: it holds throughout; don't restate "x is an integer" inside.

### Proof by contrapositive
*When:* assuming P gives a messy object but assuming ¬Q gives a clean one — "allows us to work with x initially rather than the more complicated expression 5x−7."
```
Proof. Assume that ¬Q(x).        ← state concretely: ¬("x is odd") → "x is even"
[derive ¬P(x)]
Since …, ¬P(x).  ▪
```
- A contrapositive proof **is literally a direct proof of (¬Q ⇒ ¬P)**. Negate Q correctly (every integer is even or odd, so ¬odd = even).
- One proof of P⇒Q **simultaneously is** the contrapositive proof of ¬Q⇒¬P — they are the same proof. But it establishes **neither the converse (Q⇒P) nor the inverse (¬P⇒¬Q)** (Example 3.19); only the contrapositive is equivalent. Never assume converse or inverse.
- The assumption line is self-documenting — **don't announce** "we use the contrapositive" or restate its logical equivalence in the body (Result 4.21). Put method talk in a Strategy note.

### Proof by cases
*When:* each x ∈ S has one of several properties (even/odd; <0,=0,>0; residue mod n; membership in A,B,C). "Same/opposite parity" and absolute value (a definition by cases) are strong signals.
```
Proof. We consider [N] cases.
Case 1. [concrete subhypothesis]. Then …
Case 2. […]. Then …
[for set conclusions, a synthesizing closing sentence] ▪
```
- Cases must be **exhaustive** — tie the split to a stated classification ("every integer is 3q, 3q+1, or 3q+2") so no case is silently dropped.
- Keep each case's element **arbitrary** — never plug in specific numbers (the headline anti-pattern, Problem 3.20).
- Use **fresh independent symbols** across cases and objects (the authoritative statement is in §6: reusing one k for both m=2k and n=2k+1 silently forces n=m+1, Problem 3.21).
- Nest with **Subcase 3.1, 3.2** when a case splits.

### Without loss of generality (WLOG)
*When:* two+ cases are genuinely **symmetric** (differ only by interchanging symbols), so their proofs are identical up to relabeling.
```
Without loss of generality, assume that [representative case].
[prove that single case]
```
- Legitimate **only** when truly interchangeable — *"sometimes it is rather subjective to say that two situations are similar."* Don't hide a non-symmetric case under WLOG.

### Proof by contradiction
*When:* negative-sounding results ("there is no…", "cannot be written as…", "is irrational"), or when direct/contrapositive give nothing concrete to push forward. *"In the vast majority of cases, proofs of negative-sounding results are given by contradiction."*
```
Proof. Assume, to the contrary, that [¬R, stated concretely].
[introduce symbols for any asserted objects — "say r"]
[derive a statement contradicting a hypothesis / definition / axiom / known theorem]
…, which is a contradiction.  ▪
```
- For "∀x∈S, P(x)⇒Q(x)", the contrary is **"there exists x∈S with P(x) true and Q(x) false"** — i.e. assume a counterexample exists. **Negating the whole statement is the most error-prone step** (§6).
- **Legal opening moves for proving P⇒Q are exactly three** (Fig. 5.2): assume **P** (direct); assume **¬Q** (contrapositive); assume **∃x with P∧¬Q** (contradiction). Anything else is a wrong start — assuming ¬P, assuming Q, or positing a counterexample that makes P false / Q true proves nothing about P⇒Q.
- **State the contradiction explicitly** if the reader might not see it: *"If we think that the reader may not see this, then… we should specifically state (in the proof) what the contradiction is."*
- **Don't over-engineer:** if a clean direct proof exists, a contradiction wrapper just hides it (Result 5.12 used contradiction only for practice).

### Existence proof — constructive
*When:* "there exists x∈S such that R(x)" and you can produce an explicit witness. Existence is settled the moment one valid example is exhibited and verified.
```
Proof. Let a = [explicit value] (and b = …).
Then [verify R by direct computation].
… has the desired property.  ▪
```
- Display and verify **one** witness — one suffices and is the whole job (per §1; don't supply an infinite family when one is asked, Example 7.12).
- You are **not required to derive** the witness; the discovery story belongs in a Strategy/Analysis block, not the proof. *"The proof presented of Result 5.20 is longer than necessary."*

### Existence proof — non-constructive
*When:* an object provably exists but no explicit witness is findable; a known theorem guarantees it.
```
Proof. Let f(x) = …. [verify the invoked theorem's hypotheses — continuity, sign change, odd degree]
By [Named Theorem, e.g. the Intermediate Value Theorem], there exists c ∈ (a,b) with …  ▪
```
- Be candid you produce no example (Hilbert: *"Which student is it? That we shall never know; but of his existence we can be absolutely certain."*). Cite the enabling theorem **by name**.

### Biconditional (iff)
*When:* "P if and only if Q", "P is necessary and sufficient for Q", or establishing a **characterization**. P⇔Q ≡ (P⇒Q) ∧ (Q⇒P).
```
Proof. Assume first that P. … Hence Q.
For the converse, assume that Q [or ¬P]. … Hence P.  ▪   (one box, at the very end)
```
- **Both directions are obligatory** and usually **genuinely different** — don't prove only the "easy" one, and don't let one direct proof accidentally establish both.
- **Mix techniques freely** — direct for one half, contrapositive for the other.
- **Do NOT prove a biconditional "by cases"** on whether P holds — that is the Example 7.13 error; you must produce two real implications.
- A **characterization** is a *proved* equivalent condition (flag it, it needs proof); a **definition** stipulates meaning — mathematicians "rarely use 'if and only if' in a definition." Don't conflate them.

### Disproof by counterexample (refuting a universal)
*When:* "for all x∈S, R(x)" is false. ¬(∀x, R(x)) ≡ ∃x, ¬R(x), so one false instance suffices.
```
For x = [value], R(x) is false because ….  Thus x = [value] is a counterexample; the statement is false.
```
- **One counterexample is the entire job** — *"It does not require proving some other result."* Do **not** prove the corrected statement (per §1).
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
- **Beware a step that silently assumes overlap.** The "all integers in a set are equal" fallacy (Exercise 7.42) passes from k to k+1 only by assuming two k-element subsets share an element — which fails at k+1=2. Any step that quietly assumes two instances of the hypothesis interact must hold at the *smallest* k+1, not just large ones.
- Choose the base m at the **smallest value where the claim is actually true** (tabulate small cases). If the general step needs k strictly above m, dispatch the boundary case(s) inside the step, then "we may assume that k ≥ [m+1]."
- *"Many mistakes in these proofs are due to algebra errors."* Use a least common denominator; **factor before multiplying out**.

### Induction (strong)
*When:* P(k) alone is insufficient but **P(1),…,P(k) together** suffice — recurrences reaching back more than one term (e.g. aₙ = 2aₙ₋₁ − aₙ₋₂), prime-factorization-style results.
```
Proof. We use the Strong Principle of Mathematical Induction.
[Basis] verify P(1) [or P(m)].
[Hypothesis] Assume for an arbitrary k that P(i) holds for all integers i with 1 ≤ i ≤ k.
[Step] [dispatch small k from initial values; then, once the recurrence is in force, substitute the hypothesis for ALL needed earlier terms]
By the Strong Principle of Mathematical Induction, [claim] for all n.  ▪
```
- Confirm the **recurrence is actually in force** (aₙ=2aₙ₋₁−aₙ₋₂ holds only for n≥3, so check k+1≥3, handling k=1 separately).
- *"Any result that can be proved by the Principle of Mathematical Induction can also be proved by the Strong Principle."*

### Proof by minimum counterexample
*When:* "for every positive integer n, P(n)" when induction is awkward — especially when the inductive step would need an auxiliary lemma you'd rather avoid. It is contradiction powered by Well-Ordering.
```
Proof. Assume, to the contrary, that there are positive integers n with ¬P(n).
By the Well-Ordering Principle, there is a smallest such; denote it m.
[so ¬P(m), while P(n) holds for every n with 1 ≤ n < m]
[bound m: test first values → m ≥ threshold; write m = k + c, where c ≤ (the established lower bound) so that 1 ≤ k < m and P(k) holds]
[compute the m-expression, substitute P(k), reach P(m)] …, which produces a contradiction.  ▪
```
- **Push the lower bound on m as high as the algebra needs**, and pick the shift c no larger than that bound so k = m − c stays ≥ 1. For 6 | (n³−n), knowing only m≥2 leaves a stubborn 3k(k+1) needing a parity lemma; establishing **m≥3** lets you write m = k+2 (so k≥1, P(k) holds), and a clean factor of 6 appears, avoiding the lemma. No closing "by the principle" line — the contradiction is the conclusion.

### Uniqueness
*When:* at most one element has property P (usually paired with existence for "there exists a unique…").
```
Suppose a and b both have property P. [use each against the other] Therefore a = b.   (direct)
— or — Assume, to the contrary, that a and b are DISTINCT with property P. [derive a = b] contradiction.
```

### Finite reduction, case-splits & computational certificates
*When:* you reduce a universal claim "∀x, P(x)" to **finitely many cases** — extreme rays, vertices, sign patterns, residues, parameter regimes — or back a step with an explicit computation.
- **Enumerate the WHOLE case structure.** The number of cases is set by the **coarsest partition on which the object is uniform on each piece**; check *every* piece. For a **piecewise / discontinuous / case-split** object, a shared boundary (ray, face, tie) **inherits the proof obligation of every adjacent piece** — even though the object's closed-boundary value uses only one of them. Enumerate the **conservative superset** of active-set / sign choices; never collapse to the single "representative" or maximal case. *(DDB Thm 5(iv): reducing "∀z, TT(z)≥0" to the 20 extreme rays ±(pᵢ×pⱼ) is valid only **per chamber** — because TT jumps across each hyperplane, every ray needs all four tight-type branches, 80 not 20.)*
- **Case-count tripwire.** If the structure has *k* boundary objects each with *b* independent binary choices, expect ≈ **k·2ᵇ** branches, not *k*. A certificate showing only *k* rows is visibly under-counted — a red flag.
- **Name and discharge the reduction's structural hypotheses at the point of use** — pointedness ("a linear form is nonnegative on a pointed cone iff nonnegative on its extreme rays"), which form/case is active on which region, continuity vs. jump, finiteness/boundedness ("else the infimum is −∞"). The preconditions are exactly where the gap hides.
- **Display, don't assert.** Replace "one verifies in exact arithmetic" / "a computation shows" with the **actual table, the closed-form values, or a short reproducible script + its exact output**. If the output is genuinely too large to print, give the script and a checksum — but the displayed table is the target.
- **Certificates & independent cross-checks.** Give any **machine-verifiable** claim an **independent second check** (decision procedure / SMT / a different method) and record both. **Faithfulness:** when re-typesetting, summarizing, or merging, **never delete an existing verification certificate** — a dropped certificate is a regression, not a simplification.

---

## 3. Prose and notation conventions

**Voice and openers/closers.** Use **"we"** (brings the reader into a team effort) — not "I" (egotistical), "one" (awkward), or "let's" (too casual). Standard openers: *Assume that…, Let n be…, Suppose that…, Assume, to the contrary, that…, For the converse, assume that…*. **Vary your conclusion-openers** — *Therefore, Thus, Hence, Consequently, So, It follows that, This implies that* are interchangeable; don't hammer one. The signature divisibility/parity closer: **"Since [cofactor] is an integer, [conclusion]."**

**Naming results by kind** (significance ascending in care, not size):
- **Theorem** — significant; especially results reused later. Used sparingly.
- **Result / Proposition** — the default illustrative claim.
- **Lemma** — a "helping result" (German *Hilfssatz*); justified purely by its usefulness in proving something else. Factor one out to keep the main proof clean, then cite it by name ("By Lemma 3.13, …").
- **Corollary** — deduced quickly from an earlier result.
- **Axiom** — a true statement accepted without proof.

Capitalize named results and their numbers: *Theorem 1.15, Lemma 4.11, Result 3.14.*

**Connective words — exact meanings:**
- **"Since / Because P, …"** — P is *already established*; you are deriving from it. **Never "Since…, then…"** — that fuses a causal opener with a conditional closer. Use "If P, then Q" **or** "Since P, it follows that Q".
- After **assume / suppose**, keep the word **"that"**: "Assume *that* N is normal."
- **"Let"** introduces/names a new object ("Let x ∈ A").
- **"Note that / Observe that"** flags a fact about to be used.
- **WLOG** — only for symmetric cases (above).
- **Avoid vague "any"** — ambiguous between "some" and "every"; write **"each"** or **"every"**.
- **"that" vs "which":** *that* = restrictive (no comma, essential); *which* = nonrestrictive (commas, parenthetical). Test: reads right as "which, by the way"? If not, use *that*. "Beware of wicked which's!"

**Symbols vs words:**
- **Never start a sentence with a symbol** — "The equation x²−6x+8=0 has…", not "x²−6x+8=0 has…".
- **Separate two symbols** (not in a list) with a word: "With the exception of a, the number b is…".
- **Spell out** ⇒, ∀, ∃, s.t. in finished prose. Caution with **i.e./e.g.** near math symbols.
- **Explain the type of every symbol on first use** (the rule modeled in the direct-proof skeleton). Unexplained symbols stall the reader.
- **Frozen symbols:** m, n for integers; A, B, S for sets; f for functions; lowercase a,b,c,x,y for elements. Don't repurpose a conventional letter for the wrong kind of object.
- **Matching/consistent symbols:** prefer x = 2a, y = 2b (or 2r, 2s) over a mismatched x = 2a, y = 2r. Introduce a name only where it's used **more than once** — don't put a symbol in a theorem statement that appears once ("Every bijective function has an inverse" — drop the f).
- **Repeat the variable** across a disjunction: "x = 2 *or x* = 3", not "x = 2 or 3".
- Small integers as **adjectives** → words ("exactly two roots"); as **values** → numerals ("integers less than 1,000,001").
- Many mathematicians **don't hyphenate "non-"**: nonempty, nonnegative, nonzero.

**Displayed steps (aligned-chain computation).** Long expressions and any chain linked by =, <, ≥ go in a **centered display**, one logical step per line, with **relation signs vertically aligned**:
```
Since n = 2k+1,
    n³ + 3n² − n + 4 = (2k+1)³ + 3(2k+1)² − (2k+1) + 4
                     = …                 (expand)
                     = 2(4k³+12k²+8k+3) + 1,
```
then read the final form back to the goal ("so it has the form 2m+1 and is odd"). If a chain must break **in running text**, end the line **with** the operator (+, −, <, =), never start the next line with it. **Label** a display "(1)" only if you'll cite it later, and refer back by number rather than rewriting.

---

## 4. Domain templates

**Sets (element-chasing).** To prove **C ⊆ D**: "Let x ∈ C." Unfold C's membership condition into its defining logical statement, transform it (citing set-operation definitions) into D's defining condition, close "so x ∈ D. Hence C ⊆ D." To prove **C = D**: prove **both inclusions** in separately labeled paragraphs — *"Venn diagrams … are only drawings and do not constitute a proof."* If one direction mirrors the other with sets swapped: "The proof of the reverse inclusion is similar and is therefore omitted." Forms to keep in view: A∩B = {x : x∈A and x∈B}; A−B = {x : x∈A and x∉B}; A̅ = U − A.

**Cartesian products.** State up front: "an arbitrary element of A×B is (a,b) with a∈A, b∈B." Carry **both coordinates**: from "(x,y) ∉ B×C" you may *not* conclude y∉C alone — only "x∉B **or** y∉C"; combine with a separately known fact to isolate the coordinate you need.

**Divisibility / congruence.** a | b means **b = a·c for some integer c**; a ≡ b (mod n) means **n | (a − b)**. The recurring **two-beat certification:** (1) exhibit the witness factorization, (2) note the cofactor is an integer — "= n·(kx). Since kx is an integer, n | (ka−kb)." Divisibility is existential; the conclusion isn't earned until both beats are written. Choose the **right residue form for the target** — proving an 8 | conclusion from odd x needs x = 4q+1 or 4q+3, not x = 2q+1.

**Inequalities / identities (forward-from-an-obvious-truth).** On scratch, work **backward** to a manifestly true equivalent (a square ≥ 0, a product of positives > 0); in the final proof, **open from the obvious fact** and run forward. To show ⅓x² + ¾y² ≥ xy: scratch multiplies by 12 → 4x²−12xy+9y² ≥ 0 → recognizes (2x−3y)² ≥ 0; the proof then *opens* "Since (2x−3y)² ≥ 0, …" and divides back by 12. **Every transforming step must be equivalence-preserving**, and multiplying/dividing an inequality by a negative **reverses** it.

---

## 5. Disproof and testing — decide truth before committing

On a **prove-or-disprove** item, **think out loud in a Strategy block** first: test small/edge cases (n=1, the empty set), try to divide through, look for the obstruction. *"We are essentially 'thinking out loud,' trying to convince ourselves whether the statement is true or false."* Then **state the verdict first** in the solution — "The statement is true / false." — so the reader knows whether to read a proof or a disproof.

- **Test edge cases**, since that's where universals break: empty set, n=1, degenerate/boundary values. "A×C = B×C ⇒ A = B" is **false** (if C = ∅, both products are ∅ regardless of A,B); the fix is the hypothesis "C nonempty."
- **An unrestricted universal can be false solely because its stated domain is too large.** The remedy is to *restrict the domain* and prove the **restricted** statement — which is a **different** statement, not a reinterpretation of the original. Don't claim "∀x∈S, R(x)" is "true on a subset"; say the universal over S is false, and the universal over the smaller domain T⊆S is a separate true claim.
- **Read which side is hypothesis and which is target** before testing (the Example 8.12 trap, §2 counterexample entry).
- If a false statement is "barely" false, consider whether a **small addition to the hypothesis** repairs it; then state and prove the repaired result.
- Creating new results: ask "is the converse true? what if I swap two roles? for which parameter values does it hold?" and seek the **largest set making it true**. *"Today's theorem becomes tomorrow's corollary."*

---

## 6. Self-review checklist (Ch. 3.5 / 7.4)

Read your finished proof against every item. When **reviewing**, these are the standing failure modes to hunt:

**Logical soundness**
- [ ] **Every step justified**, no gaps; each invoked fact is one the reader already knows or you have proved/cited. *"Facts used within a proof should not come as a surprise to the reader."* Properties of even/odd integers must be verified before use.
- [ ] **Quantifiers handled** — arbitrary (not specific) elements for universals; domain fixed; mixed quantifiers in the intended order.
- [ ] **Negations correct** — De Morgan applied explicitly: ¬(P∨Q) ≡ (¬P)∧(¬Q); ¬(P⇒Q) ≡ P∧¬Q; ¬(P⇔Q) ≡ (P∧¬Q)∨(Q∧¬P). The reflex error ¬(P∨Q) → ¬P∨¬Q is the most common silent bug. In contradiction proofs, negate the **whole** statement (for "P⇒Q", assume P∧¬Q — not ¬P∧¬Q).
- [ ] **Opening is one of the three legal moves** for P⇒Q (assume P / assume ¬Q / assume ∃ counterexample P∧¬Q); not assuming ¬P, Q, converse, or inverse.
- [ ] **No circularity / no arguing backward** — derivation must flow **from hypothesis to conclusion**, never start from the goal and reach a known truth (Example 7.11; the Exercise 6.58 induction that manipulates the to-be-proved equation down to a tautology).
- [ ] **Cases exhaustive** (grounded in a stated classification); **WLOG only on truly symmetric** cases; **induction basis verified**; no inductive step that silently assumes overlap (Exercise 7.42); every inequality inside the step within its valid range.

**Hypotheses and target**
- [ ] **Every hypothesis used, or its non-use noted** — if the conclusion doesn't depend on a hypothesis, prefer the simpler/stronger argument (trivial/vacuous, §2) and consider restating (Result 3.6).
- [ ] **Claims match what was to be shown** (§1) — exactly the stated statement: not a biconditional when an implication was asked, not a family when one witness suffices, not the corrected statement when a single counterexample was the job, not the swapped hypothesis/target.
- [ ] **Symbols consistent and well-chosen** — fresh symbols for independent objects (reusing one k for m=2k and n=2k+1 silently forces n=m+1, Problem 3.21); names that don't falsely suggest membership (don't call arbitrary elements "a,b" if that implies they're in A,B).

**Communication**
- [ ] **No "clearly / obviously / it is easy to see"** on any load-bearing step — the user's central standard. These words put the reader down and usually mask the author's own gap.
- [ ] **"Since"** (not "If") for established facts; **no unexplained symbol types**.
- [ ] **Contradiction stated explicitly** when nonobvious; **conclusion restated in words** at the close; **box ▪** terminates the proof.
- [ ] A **roadmap** for long/multi-part proofs only ("There are two implications to prove…"); omit for short ones.
- [ ] **Revise.** The first correct proof is rarely the cleanest — reread for a simpler route. *"Easy reading is damned hard writing."* Prefer **citing an existing theorem** to redoing error-prone computation inline (apply "x² odd iff x odd" twice rather than expanding (2y+1)⁴).

**Computational / finite-reduction**
- [ ] **Finite checks complete** — every "reduce to finitely many cases" step enumerates *all* branches (boundary and closed-vs-strict included); case count sanity-checked against ≈ k·2ᵇ, not k.
- [ ] **Reduction hypotheses stated** at the point of use — pointedness, which form/case is active per region, boundedness ("else the infimum is −∞").
- [ ] **Computations shown, not asserted** — numbers / table / reproducible script, never "one verifies in exact arithmetic" on a load-bearing step.
- [ ] **Independent cross-check** for each machine-verifiable claim (SMT / second method); **no pre-existing certificate dropped** when rewriting or summarizing.