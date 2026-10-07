# Finite reductions in paper proofs

This optional research extension supports a human-readable mathematical argument.
It is not a formal-certificate workflow and is not derived from CPZ Chapters 0
and 2-8. Consult it only when a paper relies on finite cases or computations.

## Explain the reduction

Before displaying a table or calculation, explain the original claim, the
objects being checked, and why their verification establishes that claim.
State the hypotheses of the reduction. Identify the actual feasible regions,
which formula applies in each, and how boundary points are treated.

A reader should be able to see the logical role of a computation. Give useful
small tables or explicit expressions and explain their signs, equalities, or
other relevant properties. Put large supporting data in supplementary material
while retaining the mathematical argument in the paper.

## Coverage and boundary cases

Cover every obligation that can actually arise. Exclude an infeasible sign
combination with a reason. Compress cases only through a justified symmetry,
normalization, equality, bound, or symbolic argument. Count covered obligations,
not table rows: one row can contain several cases or establish a uniform result.

For a branch formula on a region R, distinguish its values on R from the
piecewise function's actual rule on a shared boundary. If the branch extends
continuously to the closure of R, nonnegativity on R extends to that closure.
When a chamber reduction uses this fact, several adjacent branch extensions
may need checks at the same geometric point even though the actual boundary
value uses only one branch. Without the extension hypothesis, do not demand
undefined values, such as evaluating 1/x at x=0.

If k objects each have b independent, feasible binary choices, k*2^b is an
uncompressed count to compare with the argument. It is a diagnostic rather
than a compulsory row count. Project-specific ray or branch counts need their
own verified data and reduction; no particular project's count is a general rule.

## Linear forms on cones

Let L be a real linear form on a cone C in finite-dimensional real space.
To reduce nonnegativity to finitely many checks, establish a representation

    C = cone(r_1, ..., r_N) + span(ell_1, ..., ell_s).

Here cone means nonnegative linear combinations, and span permits arbitrary
real coefficients. The span accounts for directions in which the cone contains
an entire line. A suitable polyhedral representation theorem can supply this
description, but its hypotheses must be stated and checked.

Check L(r_i) >= 0 for every listed generator and L(ell_j) = 0 for every basis
direction of the lineality space. Explain why these checks suffice: every x in C
has the form sum_i alpha_i*r_i + sum_j beta_j*ell_j, with alpha_i >= 0, so

    L(x) = sum_i alpha_i*L(r_i) + sum_j beta_j*L(ell_j) >= 0.

Conversely, nonnegativity throughout C gives nonnegativity on the generators
and forces L to vanish on the lineality space, since both ell_j and -ell_j
belong to C. A full finite generating set already covers lineality; do not
require an additional check that merely duplicates it.

**Pointedness alone is insufficient.** The convex cone

    C = {(x,y): y > 0} union {(0,0)}

is pointed but has no extreme rays. Every nonzero (x,y) splits as
(x/2+1,y/2) + (x/2-1,y/2), two noncollinear members of C. Thus an extreme-ray
test is vacuous, while L(x,y)=-y is negative on every nonzero point.

A closed pointed convex cone in real finite-dimensional space is generated
by its extreme rays, but those rays need not be finite. For example,
{(x,y,z): z >= sqrt(x^2+y^2)} has infinitely many extreme rays. Closedness
repairs the general ray criterion; it does not by itself supply a finite table.

## Boundedness of the objective

For a nonempty cone containing 0, a real linear form has infimum 0 when it is
nonnegative throughout the cone, and infimum negative infinity otherwise.
Explain the dichotomy: a negative value L(c) gives L(t*c)=t*L(c) tending to
negative infinity for t>=0; otherwise L(0)=0 attains the lower bound.

For a linear objective on a nonempty polyhedron in finite-dimensional real
space, the infimum is negative infinity exactly when the objective decreases
along some recession direction; otherwise a finite minimum is attained.
A finite representation P=conv(v_1,...,v_m)+cone(r_1,...,r_n), with m>=1,
explains this: a negative generator drives descent, and nonnegative generator
values leave min_i L(v_i) as the attained minimum. The v_i need not be vertices.

An unbounded feasible region need not have an objective unbounded below:
the infimum of x over x>=0 is 0. State which boundedness property is needed.

## Supporting evidence

Preserve existing supplementary calculations, verification artifacts, and
their provenance when revising a paper. Explain what each check establishes:
arithmetic, enumeration, the reduction, and the translation of the mathematical
claim can fail separately. Two tools using the same erroneous encoding do not
verify that encoding's faithfulness. A checksum identifies an artifact; it
does not prove its mathematical claim. Independent verification may be useful,
but this skill does not require a second machine check of every claim.

These convex-geometric qualifications are research extensions. A primary
reference for finite generation and polyhedral representation is Dimitri
Bertsekas, [Convex Analysis and Optimization lecture slides](https://web.mit.edu/dimitrib/www/Convex_Slides.pdf),
PDF pages 104-108. The main guide draws its basic proof techniques from CPZ;
do not attribute this specialized material to that textbook.
