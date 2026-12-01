# Software Complexity Metric Design Specification

## 1. Purpose and scope

The aim of this docuemtn is to describe the design and implementation heuristics of the Bard metric. 

## 2. Cognitive foundations

### 2.1 Information chunks and the Bard

An information chunk is a unit of information that can be treated as one meaningful item during reasoning. A developer familiar with C need not relearn the language's standard operators and keywords each time they appear. Program-specific entities, however, require knowledge of what they represent and how they behave.

A **Bard** is the reference effort required by an average developer to learn one previously unknown programming information chunk under non-speeded conditions. It provides a common scale for expressing the estimated effort associated with both individual information elements and combinations of constraints. 

The metric uses source-level elements and their compositions as proxies for chunks. Actual chunking depends on expertise, familiarity, naming, domain knowledge and context. These factors are not estimated by the metric.

### 2.2 Linear and parallel loading

**Linear loading** occurs when units of a few information chunks can be acquired relatively sequentially without requiring many previously acquired chunks to remain simultaneously active. Under the model, each distinct linear element adds one Bard.

**Parallel loading** occurs when several pieces of information must remain active together to interpret a statement or establish the conditions under which it is reached. For example, an operation inside nested conditional statements must be understood under the conjunction of the enclosing conditions.

Working memory has limited capacity. The theoretical model distinguishes literal chunks (the information in the current unit of code) from binding chunks (the links to information or constraints elsewhere). As simultaneous demand grows, higher-order bindings may be needed to organize and maintain these relationships. The metric models this additional burden with a superlinear growth function.

### 2.3 Two independent distinctions

Linear versus superlinear describes **how effort grows**. Essential versus accidental describes **which portion of the modeled effort is classified as baseline or excess**. They are not synonyms: e. g. some nesting effort is classified as essential, and only the portion beyond the chosen threshold is classified as accidental.

## 3. Linear essential complexity

Let `u` denote the number of distinct counted linear information elements in a function. The linear contribution is:

    L = u Bards

Each distinct program-specific element is counted once within the function, rather than once per textual occurrence. This models acquiring knowledge of the element, not repeatedly reading its name.

### 3.1 Counted elements

| Element | Counting decision |
|---|---|
| Local variables, including static locals | One per distinct variable; distinct shadowed declarations represent distinct entities. |
| Formal parameters | One per distinct parameter, including parameters supplied through the function declaration. |
| Global variables | One per distinct referenced global when treated as a linear element. Cross-function modification introduces a separate dependency concern. |
| Arrays | Count the array and any distinct program-specific index operands; do not count indexing syntax. |
| Pointers | Count the pointer; dereferencing alone does not add another element. |
| Structure and union objects | Count the object and distinct referenced member identifiers. |
| Named types | Count program-specific typedef names and named structure, union and enumeration types. Built-in C types are not unknown program-specific concepts. |
| Enumeration constants | Do not count individual enum constants as additional elements under the established enum abstraction rule. |
| Function calls | Count each distinct called function name once. A call identifier must not also be counted as a variable merely because it is an identifier. |
| Macros and preprocessor identifiers | Count distinct program-specific macro or preprocessor identifiers; their conditional structure may separately contribute nesting. |

### 3.2 Excluded elements

Standard C keywords, built-in types, punctuation, ordinary operators, numeric and other literal constants, comments and repeated occurrences of an already counted entity do not independently add linear complexity. A syntactic operation may still contribute to nesting when it introduces a modeled control dependency (for example, the conditional operator).

### 3.3 Examples

The examples below show the contribution of the fragment itself, assuming its identifiers have not already been counted elsewhere in the function.

| Fragment | Counted elements | Linear contribution |
|---|---|---:|
| `x = x + 1;` | `x` | 1 |
| `*p` | `p` | 1 |
| `a[4]` | `a` | 1 |
| `a[i]` | `a`, `i` | 2 |
| `p->next` | `p`, `next` | 2 |
| `foo(x);` | `foo`, `x` | 2 |
| `foo(x); foo(x);` | `foo`, `x` | 2 |

These are entity-counting examples, not full-function totals. In particular, declarations and parameters elsewhere in a function may add further elements.

### 3.4 Dependencies outside the linear model

The theory identifies additional sources of parallel loading: globals modified elsewhere, aliasing pointers with overlapping writes, concurrent threads modifying shared data, and reentrant calls or callbacks that modify state required by unfinished computations. Such relationships cannot in general be represented adequately by counting names independently.
These aren't developed in the metric yet, but is recommended to be develoepd i nthe future to make complete use of elements and uses for more accurate metric development. 

## 4. Nesting-induced complexity

### 4.1 Composite depth

Nesting is measured in terms of active reasoning constraints, rather than indentation or brace depth. A guard represents a constraint that must be retained while reasoning about a governed region. Each active guard contributes its assigned weight to the composite depth.

    D(position) = sum of contributions of active guards at that position

Ordinary braces do not contribute a guard by themselves. Sequential controls do not accumulate as if they were nested: once a control's governed statement or block ends, its contribution is unloaded. A control may govern a single unbraced statement, including an empty statement.

### 4.2 Runtime controls

| Construct | Base contribution |
|---|---:|
| `if`, `for`, `while`, `switch`, `do` | 1 |
| `else if` | 1 (replacement of preceding branch) |
| Standalone `else` with ordinary statement or block | 1 |
| `else for`, `else while`, `else switch`, `else do` | 2 |
| `case`, `default` | 0 additional |
| Ordinary block `{ ... }` | 0 additional |

Boolean dependency contributions are added where applicable (Section 4.3).

An `else` branch unloads the preceding `if` branch rather than stacking the two mutually exclusive alternatives. An `else if` is a continuation with one base guard, not two. An `else` followed by another kind of control retains the additional branch constraint, hence the base contribution of two.

A `do ... while` is one control; the trailing `while` is not counted as a second loop. Its condition can add Boolean dependency depth to the existing guard.

A `switch` contributes one guard. Individual case labels are not treated as independently nested controls. A macro invocation followed by a block is not automatically assigned a control guard merely because it resembles a control statement.

Example of an empty loop body:

```c
for (p = at.next; p && p->op != LIO_WRITE; p = p->next);
if (!p) break;
```

The semicolon terminates the loop. The following `if` is outside it. The loop condition contains one Boolean dependency level; the loop's composite contribution is two, but the following `if` does not inherit that contribution.

### 4.3 Boolean dependencies in runtime control heads

The Boolean bonus measures dependency depth, not the number of operators or operands. A flat chain of the same logical operator introduces one level; combining logical groups introduces further levels. Redundant outer parentheses do not add depth.

Define `b(e)` recursively for a condition expression `e`:

1. Strip redundant enclosing parentheses.
2. If the expression has top-level `||` separators, split into operands and return one plus the maximum operand depth.
3. Otherwise, if it has top-level `&&` separators, split into operands and return one plus the maximum operand depth.
4. Otherwise, return zero.

The runtime control contribution is its base guard weight plus `b(e)`.

| Condition | Boolean bonus | Ordinary `if` contribution |
|---|---:|---:|
| `a` | 0 | 1 |
| `!a` | 0 | 1 |
| `a & b` | 0 | 1 |
| `a && b && c` | 1 | 2 |
| `a || b || c` | 1 | 2 |
| `a && (b || c)` | 2 | 3 |
| `a || b && c` | 2 | 3 |
| `a && (b || (c && d))` | 3 | 4 |

The bitwise operators `&` and `|` are not logical dependency separators. Parentheses, brackets, braces, strings and comments are respected when identifying top-level operators. This is a structural approximation, not a full semantic analysis of Boolean expressions embedded inside arbitrary calls or other expressions.

**Current rule versus earlier design:** an earlier decision discussed capping the Boolean bonus at two. The current runtime calculation has no such cap. This specification records the current behavior rather than silently reinstating the cap. The discrepancy remains a design point to resolve if the cap is intended.

### 4.4 Preprocessor conditions

Conditional compilation introduces a constraint on the configurations in which code exists. `#if`, `#ifdef` and `#ifndef` introduce one base guard. Nested preprocessor conditions can combine with each other and with runtime controls.

`#elif` and `#else` replace the contribution of the current conditional-compilation branch rather than introducing an additional nested branch. `#endif` closes the guard.

The current preprocessor Boolean rule differs from the runtime dependency-depth rule: the presence of `&&` adds one and the presence of `||` adds one, irrespective of repetition or grouping. Thus the maximum Boolean bonus in a preprocessor head is two. A plain `#else` has base contribution one.

### 4.5 Conditional operator

The ternary operator `condition ? expression1 : expression2` introduces a reasoning constraint without requiring an explicit statement-level control. In ordinary statement expressions its base contribution is one, with a presence-based Boolean bonus of one for `&&` and one for `||` in the recognized condition.

The current recognition opens the ternary guard at `?` and closes it at the matching `:` (or statement termination if still open). It does not model both alternative expressions as separate full-lifetime branch guards. Nested ternaries can overlap. Ternaries recognized within preprocessor conditions contribute one per recognized guard. Ternaries embedded in runtime control heads are not independently scanned by the current runtime-head rule.

These details describe the current operational approximation; they should not be read as a claim that every semantic dependency of a conditional expression is captured.

### 4.6 Goto disruption

A `goto` introduces a nonstructured transfer of control. It contributes one additional guard at the selected occurrence of each distinct target label within a function.

When multiple goto statements refer to the same target, retain the occurrence with the greatest composite depth before adding the goto contribution. If several occurrences have the same depth, retain the earliest one. Other occurrences targeting that label do not add another goto guard. Different target labels are treated separately. The label declaration itself adds no guard.

This rule avoids charging the same target repeatedly while placing its disruption at the most demanding recognized context. It does not model the full control-flow graph or the distance to the destination.

## 5. Reasoning pockets

### 5.1 Definition

A reasoning pocket is a bottommost region in which the composite load reaches a strict local maximum. A local maximum may be a plateau: depth rises to a value, remains at that value for one or more samples, and subsequently falls. Such a plateau forms a pocket seed.

A pocket is not simply every control statement, every line, or every possible execution path. It represents a local concentration of simultaneously active constraints.

### 5.2 Shared constraints and dominance

Several pockets may share enclosing guards. Charging the full raw depth of every pocket would repeatedly charge those shared constraints. The metric therefore resolves shared contributions bottom-up through the guard hierarchy.

When pockets meet at a common enclosing guard, the dominant pocket inherits the shared contribution; weaker pockets retain their already accumulated local contributions and are frozen with respect to that shared contribution. This distinguishes the raw local maximum used to locate a pocket from the final score assigned to it.

For illustration, consider an outer guard containing one branch with a single inner guard and another branch with two nested inner guards. The raw local depths are two and three. Under the dominance principle, the common outer guard is assigned to the stronger pocket, yielding scores three and one rather than charging the outer guard twice. This is a conceptual illustration of the design, not an independently verified execution trace of the merge routine.

The final result is a multiset of positive pocket scores, conventionally represented in descending order, for example:

    [8, 2, 2]

Repeated equal scores represent separate pockets and must not be deduplicated. A function without recognized nesting has an empty pocket list and zero nesting effort.

Let `p` be the number of final pockets and `v_i` the final score of pocket `i`. All effort formulas below use these final scores, not the raw local maxima.

## 6. Superlinear effort models

Two alternative growth functions are retained for empirical comparison. Both receive exactly the same pocket scores. Neither changes the definition of a pocket or the assignment of shared constraints.

### 6.1 Exponential model

For a positive pocket score `v`:

    f_exp(v) = 2^(v - 1)

The subtraction of one in the exponent anchors a single constraint at one Bard: `f_exp(1) = 1`. Each additional unit doubles the estimated effort. This normalization does not reduce the pocket score itself and does not shift the accidental threshold.

Total nesting effort:

    N_exp = sum_i 2^(v_i - 1)

Whole complexity:

    C_exp = u + N_exp

### 6.2 Power model

For a positive pocket score `v`:

    f_power(v) = v^2.5

The exponent 2.5 replaces the earlier quadratic exponent of two, motivated by the project's investigation of psychological learning-effort literature. It is a candidate growth function, not a claim that a universal exponent has been established for software comprehension.

Total nesting effort:

    N_power = sum_i v_i^2.5

Whole complexity:

    C_power = u + N_power

Both functions assign zero effort to absent or zero-depth pockets. The power model produces fractional Bard estimates; retain their precision during calculation.

| Pocket score | Power (2.5) | Exponential |
|---:|---:|---:|
| 1 | 1.00 | 1 |
| 2 | 5.66 | 2 |
| 3 | 15.59 | 4 |
| 4 | 32.00 | 8 |
| 5 | 55.90 | 16 |
| 6 | 88.18 | 32 |
| 7 | 129.64 | 64 |
| 8 | 181.02 | 128 |
| 9 | 243.00 | 256 |
| 10 | 316.23 | 512 |

The power model assigns greater effort to moderate depths; the exponential model overtakes it at integer depth nine and grows much faster thereafter. Comparing the models tests the influence of the growth function independently of pocket detection.

## 7. Essential and accidental complexity

Essential complexity denotes the baseline effort retained by the model. Accidental complexity denotes the excess nesting effort beyond an agreed threshold. These are operational classifications: a score alone cannot prove that a particular constraint is avoidable or that a refactoring can remove it while preserving behavior.

The current threshold is **T = 5**, applied to the final pocket score in both growth models. A pocket of score five has no accidental contribution. A pocket of score six is the first integer score with a positive accidental contribution.

For either growth function `f`, define:

    E_nesting = sum_i f(min(v_i, T))
    A         = sum_i [f(v_i) - f(min(v_i, T))]
    N         = E_nesting + A
    E         = u + E_nesting
    C         = E + A = u + N

Only positive pockets participate. The threshold is applied separately to each pocket, not to the total depth or the sum of pocket scores.

### 7.1 Exponential split

    E_nesting_exp = sum_i 2^(min(v_i, 5) - 1)
    A_exp         = sum_(i: v_i > 5) [2^(v_i - 1) - 16]
    C_exp         = u + E_nesting_exp + A_exp

The essential cap is `2^(5 - 1) = 16` Bards per pocket. Subtracting this cap retains the baseline effort and classifies only the excess as accidental.

### 7.2 Power split

    E_nesting_power = sum_i min(v_i, 5)^2.5
    A_power         = sum_(i: v_i > 5) [v_i^2.5 - 5^2.5]
    C_power         = u + E_nesting_power + A_power

The essential cap is `5^2.5`, approximately 55.9017 Bards per pocket.

### 7.3 Threshold interpretation

The earlier quadratic calculation used a threshold of three. The current comparison uses five for both models, in accordance with the exponential formulation in the paper. Holding the threshold constant isolates the effect of the growth function. Five is a chosen modeling boundary, not a demonstrated universal point at which nesting becomes avoidable.

Writing `v_i > 4` instead of `v_i > 5` in the exponential accidental sum would include score-five pockets with zero contribution and would not change the result if the subtraction remained 16. The strict condition `v_i > 5` expresses the positive-excess boundary more clearly.

## 8. Worked function-level calculation

Suppose a function contains 20 distinct linear elements and has final pocket scores `[8, 2, 2]`.

### Exponential

    Linear essential = 20
    Essential nesting = 16 + 2 + 2 = 20
    Accidental nesting = (128 - 16) = 112
    Total nesting = 132
    Whole essential = 40
    Whole complexity = 152

### Power

    Linear essential = 20
    Essential nesting = 5^2.5 + 2^2.5 + 2^2.5 = 67.2154...
    Accidental nesting = 8^2.5 - 5^2.5 = 125.1176...
    Total nesting = 192.3330...
    Whole essential = 87.2154...
    Whole complexity = 212.3330...

| Measurement | Power | Exponential |
|---|---:|---:|
| Linear essential | 20 | 20 |
| Essential nesting | 67.22 | 20 |
| Accidental nesting | 125.12 | 112 |
| Total nesting | 192.33 | 132 |
| Whole essential | 87.22 | 40 |
| Whole complexity | 212.33 | 152 |

Values are rounded for display only. Independently rounded components may differ from the displayed total by 0.01.

## 9. Interpretation and reported measurements

The function-level measurements comprise the pocket score list, the linear essential count, and three values for each growth model: essential nesting, accidental nesting and whole complexity. The label **Essential** denotes the linear count alone; whole essential complexity is that count plus essential nesting. Executable lines of code and Modified McCabe may accompany the results as separate comparison measures, but do not enter either Bard formula.

The pocket list should be retained when comparing results: identical total scores can arise from different distributions of nesting. The accidental component highlights deep pockets that warrant investigation, not necessarily refactoring. The whole score combines information volume with the estimated effort of overlapping constraints.

Useful consistency properties include:

- A function without pockets has whole complexity equal to its linear count under both models.
- A pocket of score one contributes one Bard under either model.
- Every pocket of score at most five contributes zero accidental complexity.
- Adding a distinct positive pocket increases whole complexity; adding a repeated textual occurrence of an already counted linear entity does not by itself increase the linear count.
- Essential and accidental components are nonnegative and sum to whole complexity when linear essential effort is included.
- Changing the growth function or accidental threshold must not change the underlying pocket scores or linear count.

## 10. Empirical evaluation and limits

The evaluation design compares developer judgments across functions of approximately equal token size but substantially different metric scores. Groups of three or four functions are drawn from the same open-source project, with multiple groups possible for larger projects. Familiar contributors judge simplicity of working with the functions (including relevant surrounding code) and potential simplification through refactoring. The two questions address related but distinct aspects of the metric. Holding size approximately constant makes the comparison more demanding than merely demonstrating a relationship between size and complexity.

The two growth functions should be evaluated on the same functions and judgments, using the same pocket extraction, linear counting and threshold. Within-group ordering and pairwise agreement can be examined without treating the selected functions as a representative population sample. No empirical superiority of either growth model is asserted here.

Important limitations:

- The model is currently scoped to C functions and uses structural heuristics, not complete semantic resolution of every identifier, macro expansion, alias or control-flow dependency.
- The effort associated with individual program-specific elements is normalized to one Bard; actual learning effort varies.
- Nonlocal state dependencies, concurrency and reentrancy are theoretical extensions, not fully measured components of the current score.
- The growth functions and threshold are hypotheses or operational choices. Their numerical values require empirical evaluation; working-memory theory alone does not establish them.
- Essential and accidental scores do not establish the minimum complexity of a behaviorally equivalent implementation.

## 11. Design status and verification boundaries

This specification records the current dual-model calculation (power exponent 2.5, exponential base 2, accidental threshold 5), together with the established linear and nesting design decisions. The current nesting and reporting source was inspected for the calculation and guard rules. The linear counting source and the shared-pocket merge source were not available for direct inspection during preparation; their sections describe the recorded design decisions, not a fresh audit of every implementation detail. The full paper and underlying psychology studies were also not inspected, so no unverified bibliographic claims or experimental derivations are included.

The uncapped runtime Boolean depth versus the earlier proposed cap of two is explicitly recorded in Section 4.3. The exact tie-breaking behavior for equal-strength pockets in the dominance merge is not specified here because it was not independently verified. These are verification points, not newly introduced metric rules.
