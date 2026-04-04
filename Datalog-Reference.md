# Datalog Reference

Minigraf uses a Datalog dialect with EDN (Extensible Data Notation) syntax, inspired by Datomic and XTDB.

## Commands

All interaction goes through `db.execute(string)` or the interactive REPL.

```
(transact [ facts... ])                    — assert facts
(transact { options } [ facts... ])        — assert with valid-time options
(retract [ facts... ])                     — retract facts
(query [ :find vars :where clauses ])      — query
(rule [ (head args) body-clauses... ])     — define recursive rule
```

---

## Facts

A fact is a triple `[entity attribute value]` — optionally extended with valid time.

```datalog
;; Basic triple
[:alice :person/name "Alice"]
[:alice :person/age 30]
[:alice :friend :bob]           ;; value is an entity ref

;; 5-element form: per-fact valid time override
[:alice :employment/status :active "2023-01-01" "2024-01-01"]
;; [entity attribute value valid-from valid-to]
```

### Value types

| Type | Example |
|---|---|
| String | `"Alice"` |
| Integer | `42`, `-7` |
| Float | `3.14` |
| Boolean | `true`, `false` |
| Entity ref | `:bob` (keyword that resolves to an entity) |
| Keyword | `:status/active` |
| Null | `nil` |

Entities are UUIDs internally; you can use keywords as shorthand in the REPL (they are resolved to stable UUIDs per session).

---

## Transact

```datalog
;; Assert multiple facts atomically
(transact [[:alice :person/name "Alice"]
           [:alice :person/age 30]
           [:alice :friend :bob]])

;; With transaction-level valid time (applies to all facts in the batch)
(transact {:valid-from "2023-01-01" :valid-to "2024-06-30"}
          [[:alice :employment/status :active]])

;; Per-fact valid time override (5-element vector)
(transact [[:alice :employment/status :active "2023-01-01" "2024-01-01"]
           [:alice :employment/status :contractor "2024-01-01" "2025-01-01"]])
```

Valid-time values are ISO 8601 strings (`"2024-01-15"` or `"2024-01-15T10:00:00Z"`). Omitting `:valid-to` leaves it open-ended (valid forever).

---

## Retract

```datalog
;; Retract a specific fact triple
(retract [[:alice :friend :bob]])

;; Retract multiple facts
(retract [[:alice :person/age 30]
          [:alice :employment/status :active]])
```

Retraction records a new fact with `asserted = false`. The original fact remains in history and is visible via time-travel queries.

---

## Query

```datalog
;; Basic find
(query [:find ?name
        :where [?e :person/name ?name]])

;; Multi-clause join
(query [:find ?friend-name
        :where [:alice :friend ?friend]
               [?friend :person/name ?friend-name]])

;; Bind a specific entity
(query [:find ?age
        :where [:alice :person/age ?age]])
```

### Variables

Variables start with `?`. They are unified across clauses — the same variable in two clauses constrains them to the same value.

### Where clauses

Each clause is `[entity attribute value]`. Any position can be a variable, a literal, or a keyword entity ref.

```datalog
[?e :person/name ?name]      ;; bind entity and name
[:alice :friend ?friend]     ;; bind friend of alice
[?e :person/age 30]          ;; find all entities aged 30
```

---

## Bi-temporal Queries

Every fact has two time dimensions:

- **Transaction time** (`tx_count`) — when the fact was recorded in the database. Auto-managed, immutable, monotonic.
- **Valid time** (`valid_from` / `valid_to`) — when the fact was true in the real world. Set by the caller; can be backdated or pre-dated.

### `:as-of` — time travel by transaction time

```datalog
;; Query as of transaction counter 50
(query [:find ?status
        :as-of 50
        :where [:alice :employment/status ?status]])

;; Query as of an ISO 8601 timestamp (matches the tx_count recorded at that wall-clock time)
(query [:find ?status
        :as-of "2024-01-15T10:00:00Z"
        :where [:alice :employment/status ?status]])
```

### `:valid-at` — time travel by valid time

```datalog
;; Query facts that were valid on a specific date
(query [:find ?name
        :valid-at "2023-06-01"
        :where [:alice :person/name ?name]])
```

### Combined bi-temporal query

```datalog
;; Both axes at once: what did we record (tx time) about what was true (valid time)
(query [:find ?status
        :as-of "2024-01-15T10:00:00Z"
        :valid-at "2023-06-01"
        :where [:alice :employment/status ?status]])
```

### `:any-valid-time` — ignore valid-time filter

```datalog
;; Return facts regardless of valid time (see all versions)
(query [:find ?name :valid-at :any-valid-time :where [?e :person/name ?name]])
```

---

## Negation

### `not` — stratified negation

Exclude outer bindings where all body variables are pre-bound and the pattern matches.

```datalog
;; Exclude entities that have a :banned attribute
(query [:find ?e
        :where [?e :person/name ?name]
               (not [?e :banned true])])

;; Multi-clause not: exclude if BOTH patterns match
(query [:find ?e
        :where [?e :person/name ?name]
               (not [?e :role :admin]
                    [?e :active true])])

;; not in a rule body
(rule [(eligible ?x)
       [?x :applied true]
       (not (rejected ?x))])
```

All variables in a `not` body must be bound by outer clauses (safety / range-restriction). Nested `not` is rejected at parse time.

### `not-join` — existentially-quantified negation

Exclude outer bindings when there *exists* some assignment to inner-only variables that satisfies the body. Only the explicitly listed `join_vars` are shared from the outer binding; all other body variables are fresh/unbound.

```datalog
;; Exclude ?e if there exists any ?tag such that (?e :has-tag ?tag) and (?tag :is-bad true)
(query [:find ?e
        :where [?e :person/name ?name]
               (not-join [?e]
                         [?e :has-tag ?tag]
                         [?tag :is-bad true])])

;; Multiple join variables
(query [:find ?e
        :where [?e :name ?n]
               [?e :role ?r]
               (not-join [?e ?r]
                         [?e :has-role ?r]
                         [?r :is-admin true])])

;; not-join in a rule body
(rule [(eligible ?x)
       [?x :applied true]
       (not-join [?x]
                 [?x :dep ?d]
                 [?d :status :rejected])])
```

**Contrast with `not`**: `not` requires all body variables to be pre-bound by outer clauses. `not-join` allows inner variables (`?tag`, `?d` above) that are fresh — not mentioned in `join_vars` — to be existentially quantified.

**Safety constraint**: every variable in `join_vars` must be bound by an outer clause — enforced at parse time. Nesting `not-join` inside `not` or another `not-join` is rejected.

### Stratification

Negation uses stratified evaluation (Datalog^¬). The rule dependency graph is analysed at registration time:

- Rules with `not` / `not-join` bodies referencing a predicate `p` create a *negative dependency* on `p`.
- If a negative cycle is detected (e.g. rule A negates rule B and rule B negates rule A), `register_rule` returns an error and the rule is not added.
- Non-recursive negation is always safe.

```datalog
;; This is REJECTED — negative cycle: p not→ q, q not→ p
(rule [(p ?x) (not (q ?x))])
(rule [(q ?x) (not (p ?x))])
;; Error: unstratifiable: predicate 'p' is involved in a negative cycle through 'q'
```

---

## Disjunction

### `or` — match any branch

```datalog
;; Succeeds if any branch matches.
(or clause1 clause2 ...)

;; Use (and ...) to group multiple clauses into one branch:
(or (and clause1 clause2 ...) clause3 ...)
```

All branches must introduce the same set of new variables.

### `or-join` — existentially-quantified disjunction

```datalog
;; join_vars are shared with the outer query.
;; Variables inside branches but not in join_vars are private (existential).
(or-join [?v1 ?v2] branch1 branch2 ...)
(or-join [?v1] (and [?v1 :a ?priv1]) (and [?v1 :b ?priv2]))
```

All `join_vars` must be bound by preceding clauses. Branch-private variables do not appear in query results.

### Branch contents

Each branch (or a single clause) may contain any `WhereClause`: `Pattern`, `RuleInvocation`, `not`, `not-join`, `Expr`, and nested `or`/`or-join`.

### Safety

- `or`: all branches must introduce the same set of new variable names. Mismatched sets → parse error.
- `or-join`: all `join_vars` must be bound by a preceding clause → parse error if not.

---

## Aggregation

Scalar aggregates appear in the `:find` clause as `(func ?var)`. All aggregates skip `null` values silently (SQL semantics).

**Supported functions**: `count`, `count-distinct`, `sum`, `sum-distinct`, `min`, `max`

```datalog
;; count — total number of non-null bindings
(query [:find (count ?e)
        :where [?e :person/name _]])

;; count-distinct — distinct non-null values
(query [:find (count-distinct ?tag)
        :where [?e :note/tag ?tag]])

;; sum / sum-distinct
(query [:find ?dept (sum ?salary)
        :where [?e :dept ?dept]
               [?e :salary ?salary]])

;; min / max — works on Integer, Float, and String
(query [:find (min ?ts)
        :where [?e :event/timestamp ?ts]])
```

### Grouping

When the `:find` clause mixes plain variables and aggregates, the plain variables are grouping keys — one output row per unique combination.

```datalog
;; One row per department: ("eng" 3), ("hr" 1), …
(query [:find ?dept (count ?e)
        :where [?e :dept ?dept]])
```

### `:with` clause

`:with` adds extra variables to the grouping key without including them in the output. This prevents two rows with the same `:find` values but different identities from collapsing into one group before aggregation.

```datalog
;; Without :with — two employees with same dept+salary form one group
;; With :with ?e  — each employee gets its own group (finer-grained)
(query [:find ?dept (sum ?salary)
        :with ?e
        :where [?e :dept ?dept]
               [?e :salary ?salary]])
```

### Empty-result semantics

| Aggregate | No bindings, no grouping vars | No bindings, with grouping vars |
|-----------|-------------------------------|---------------------------------|
| `count` / `count-distinct` | `[[0]]` | empty set |
| `sum` / `min` / `max` | empty set | empty set |

### Type rules

- `sum` / `sum-distinct`: Integer inputs → Integer result; any Float input → Float result (widening). Non-numeric, non-null values → runtime error.
- `min` / `max`: Comparable types (Integer, Float, String). Mixing Integer and Float → runtime error. Non-comparable types (Boolean, Ref, Keyword) → runtime error.

---

## Window Functions

Window functions appear in the `:find` clause as `(func ?v :over (...))`. They annotate each result row with a computed value — unlike aggregates, they do **not** collapse rows.

### Syntax

```datalog
(func ?v :over (:partition-by ?p :order-by ?o))
(func ?v :over (:partition-by ?p :order-by ?o :desc))
(func ?v :over (:order-by ?o))          ;; no partition — whole result is one partition
(rank :over (:order-by ?o))             ;; no input variable for rank / row-number
(row-number :over (:order-by ?o))
```

`:partition-by` is optional. `:order-by` is required. `:desc` reverses the sort order (default is ascending).

### Supported window functions

| Function | Input variable | Semantics |
|---|---|---|
| `sum ?v :over (…)` | required | Cumulative sum from partition start to current row |
| `count ?v :over (…)` | required | Cumulative count from partition start to current row |
| `min ?v :over (…)` | required | Running minimum over rows seen so far in partition |
| `max ?v :over (…)` | required | Running maximum over rows seen so far in partition |
| `avg ?v :over (…)` | required | Running average over rows seen so far in partition |
| `rank :over (…)` | none | Rank within partition (ties share rank, next rank skips) |
| `row-number :over (…)` | none | Sequential 1-based row number within partition |

`lag` and `lead` are not supported in this version.

Frame semantics: all window functions use **unbounded-preceding** (accumulate from the first row in the partition up to and including the current row). Sliding frames (`:rows N preceding`) are deferred to a future release.

### Examples

```datalog
;; Cumulative salary sum ordered by hire date, partitioned by department
(query [:find ?e ?dept (sum ?salary :over (:partition-by ?dept :order-by ?hire))
        :where [?e :employee/dept ?dept]
               [?e :employee/salary ?salary]
               [?e :employee/hire-date ?hire]])

;; Rank employees within each department by salary (highest first)
(query [:find ?e ?dept (rank :over (:partition-by ?dept :order-by ?salary :desc))
        :where [?e :employee/dept ?dept]
               [?e :employee/salary ?salary]])

;; Row number over all events ordered by tx-count (bi-temporal use case)
(query [:find ?e (row-number :over (:order-by ?tx))
        :any-valid-time
        :where [?e :event/type :login]
               [?e :db/tx-count ?tx]])

;; Mix aggregate and window in same query (aggregate collapses first, window annotates after)
(query [:find ?dept (count ?e) (rank :over (:order-by ?dept))
        :where [?e :employee/dept ?dept]])
```

### Mixed aggregate + window queries

When a `:find` clause contains both plain aggregates (e.g. `(count ?e)`) and window functions (e.g. `(rank :over (...))`), aggregation runs first — collapsing rows into one per group — and then window functions annotate the collapsed rows.

### Type rules

- `sum` / `avg`: Integer inputs → Integer/Float result; any Float input → Float result. Non-numeric, non-null → runtime error.
- `min` / `max`: Comparable types (Integer, Float, String). Mixing Integer and Float → runtime error.
- `rank` / `row-number`: always return `Integer`.
- `count`: always returns `Integer`, counts non-null rows only.

---

## User-Defined Functions

Minigraf supports two categories of UDFs registered via the Rust API: **custom aggregate functions** and **custom predicate functions**. Both integrate with the standard query syntax.

### Custom Aggregate Functions

Register with `Minigraf::register_aggregate(name, init, step, finalise)`:

```rust
// Geometric mean: init = (product=1.0, count=0), step multiplies, finalise takes nth root
db.register_aggregate(
    "geomean",
    || Box::new((1.0f64, 0u64)),                         // init
    |state, val| {                                        // step
        let s = state.downcast_mut::<(f64, u64)>().unwrap();
        if let Value::Float(f) = val { s.0 *= f; s.1 += 1; }
        else if let Value::Integer(i) = val { s.0 *= *i as f64; s.1 += 1; }
    },
    |state| {                                             // finalise
        let s = state.downcast_ref::<(f64, u64)>().unwrap();
        if s.1 == 0 { Value::Null } else { Value::Float(s.0.powf(1.0 / s.1 as f64)) }
    },
)?;
```

Use in a `:find` clause exactly like any built-in aggregate:

```datalog
;; Grouping aggregate
(query [:find (geomean ?score)
        :where [?e :item/score ?score]])

;; With grouping variable
(query [:find ?dept (geomean ?score)
        :where [?e :employee/dept ?dept]
               [?e :employee/score ?score]])
```

Custom aggregates also work in `:over` window clauses:

```datalog
(query [:find ?e (geomean ?score :over (:partition-by ?dept :order-by ?score))
        :where [?e :employee/dept ?dept]
               [?e :employee/score ?score]])
```

### Custom Predicate Functions

Register with `Minigraf::register_predicate(name, f)`. The name must end with `?` by convention (not enforced):

```rust
db.register_predicate(
    "email?",
    |v| matches!(v, Value::String(s) if s.contains('@')),
)?;
```

Use in a `:where` clause as a single-argument filter:

```datalog
(query [:find ?e
        :where [?e :person/email ?addr]
               [(email? ?addr)]])
```

### Runtime Resolution

Unknown function names in `:find` aggregates, `:over` window clauses, and `[(name? ?var)]` filter expressions are **not rejected at parse time** — the parser emits `WindowFunc::Udf(name)`, `UnaryOp::Udf(name)`, etc. and defers validation to execution. If the name is not registered when the query runs, the executor returns an `Err` with a clear message.

This means queries referencing UDFs can be parsed and stored before the UDF is registered, and will succeed once registration occurs.

---

## Arithmetic & Predicate Expressions

Expression clauses appear in `:where` as a vector whose first element is a list `(op ...)`.

### Filter predicates

A filter clause keeps the current binding if the expression evaluates to a truthy value. No new variable is introduced.

```datalog
;; Comparison filters
[(< ?age 30)]
[(>= ?salary ?min-salary)]
[(= ?status :active)]
[(!= ?role :admin)]

;; Type predicate filters
[(string? ?name)]
[(integer? ?count)]
[(float? ?ratio)]
[(boolean? ?flag)]
[(nil? ?maybe)]

;; String predicate filters
[(starts-with? ?tag "work")]
[(ends-with? ?file ".rs")]
[(contains? ?bio "engineer")]
[(matches? ?email "^[^@]+@[^@]+$")]   ;; regex validated at parse time
```

### Arithmetic bindings

An arithmetic binding evaluates the expression and binds the result to an output variable.

```datalog
;; Basic arithmetic
[(+ ?price ?tax) ?total]
[(* ?price ?qty) ?subtotal]
[(- ?gross ?cost) ?profit]
[(/ ?total ?count) ?average]

;; Nested expressions
[(+ (* ?a 2) ?b) ?result]

;; Type predicate as binding (binds true or false)
[(integer? ?v) ?is-int]
[(string? ?v) ?is-str]
```

Combine with aggregation:

```datalog
(query [:find (sum ?total)
        :where [?e :order/price ?price]
               [?e :order/qty ?qty]
               [(* ?price ?qty) ?total]])
```

### Operators

**Comparison** (return `Boolean`): `<` `>` `<=` `>=` `=` `!=`

**Arithmetic** (return `Integer` or `Float`): `+` `-` `*` `/`

**String predicates** (return `Boolean`): `starts-with?` `ends-with?` `contains?` `matches?`

**Type predicates** (return `Boolean`): `string?` `integer?` `float?` `boolean?` `nil?`

### Semantics

- `<` `>` `<=` `>=` require both operands to be numeric (`Integer` or `Float`); type mismatch → row silently dropped
- `=` / `!=` use structural equality; type mismatch returns `false` / `true` (not an error)
- `Integer + Float` → `Float` (widening promotion); integer `/` integer → integer (truncation)
- Division by zero → row silently dropped; NaN result → row silently dropped
- `is_truthy`: `Boolean(true)`, non-zero `Integer`, non-zero `Float` → true; everything else → false
- `matches?` pattern is validated at parse time; an invalid regex is a parse error
- Expressions inside `not` / `not-join` bodies are evaluated correctly

### Safety check

All `?var` references in an expression clause must be bound by earlier `:where` clauses. An unbound variable is a parse-time error.

---

## Recursive Rules

Rules define named relations that can be used in queries. They support recursion, enabling graph traversal.

```datalog
;; Define a rule
(rule [(reachable ?from ?to)
       [?from :connected ?to]])

;; Base + recursive case
(rule [(reachable ?from ?to)
       [?from :connected ?intermediate]
       (reachable ?intermediate ?to)])

;; Use the rule in a query
(query [:find ?dest
        :where (reachable :node-a ?dest)])
```

Rules use semi-naive fixed-point evaluation. Cycles in the graph are handled correctly — the evaluator converges on the fixed point without infinite loops.

### Family tree example

```datalog
(rule [(ancestor ?a ?d) [?a :parent ?d]])
(rule [(ancestor ?a ?d) [?a :parent ?m] (ancestor ?m ?d)])

(query [:find ?ancestor
        :where (ancestor :charlie ?ancestor)])
```

---

## Prepared Statements (Rust API)

Parse and plan a query once; execute it many times with different bind values — including temporal filters — without re-parsing or re-planning on each call.

### Syntax

`$identifier` tokens (dollar sign + identifier) are **bind slots** — named parameters substituted at execute time:

```datalog
;; Entity slot, as-of slot, valid-at slot
(query [:find ?status
        :as-of $tx
        :valid-at $date
        :where [$entity :employment/status ?status]])
```

### Bind slot positions and permitted types

| Position | Permitted `BindValue` variants |
|---|---|
| Entity in pattern (`[$entity :attr ?v]`) | `Entity(Uuid)` |
| Value in pattern (`[?e :attr $val]`) | `Val(Value)` |
| `:as-of $tx` | `TxCount(u64)`, `Timestamp(i64)` |
| `:valid-at $date` | `Timestamp(i64)`, `AnyValidTime` |

**Attribute position is not parameterisable** — substituting the attribute name at execute time would make it impossible to select the correct index at prepare time, defeating plan reuse.

### API

```rust
use minigraf::{Minigraf, OpenOptions, BindValue};

let db = OpenOptions::new().path("agents.graph").open()?;

// Prepare once — parses, validates, and computes the query plan
let pq = db.prepare(
    "(query [:find ?belief
             :as-of $tx
             :where [$entity :belief/value ?belief]])"
)?;

// Execute many times — plan is reused, only bind values are substituted
let r1 = pq.execute(&[
    ("tx",     BindValue::TxCount(50)),
    ("entity", BindValue::Entity(alice_id)),
])?;

let r2 = pq.execute(&[
    ("tx",     BindValue::TxCount(75)),
    ("entity", BindValue::Entity(bob_id)),
])?;
```

### Notes

- `PreparedQuery` holds `Arc` clones of the live fact store — each `execute()` sees the current state (including facts transacted after `prepare()`)
- `db.execute(str)` string API is unchanged — no breaking change
- `BindValue::AnyValidTime` is the programmatic equivalent of writing `:any-valid-time` in the query string

---

## Explicit Transactions (Rust API)

```rust
let mut tx = db.begin_write()?;
tx.execute(r#"(transact [[:alice :person/age 31]])"#)?;
tx.execute(r#"(retract [[:alice :person/age 30]])"#)?;
tx.commit()?;   // or tx.rollback()
```

All operations within a `WriteTransaction` are atomic. On rollback or drop without commit, all changes are discarded.

---

## REPL Commands

Run `cargo run` to start the interactive REPL.

```
minigraf> (transact [[:alice :person/name "Alice"]])
minigraf> (query [:find ?name :where [?e :person/name ?name]])
minigraf> (rule [(friend-of-friend ?a ?c) [?a :friend ?b] [?b :friend ?c]])
```

Multi-line input is supported — press Enter on an incomplete expression to continue on the next line. Lines starting with `;` are comments. `Ctrl-D` exits.

---

## Constraints and Limits

- **Max fact size (file-backed)**: 4 080 serialised bytes per fact. Facts that exceed this are rejected at insertion with a clear error. In-memory databases have no limit.
- **Entities**: UUIDs internally; keywords in the REPL resolve to stable per-session UUIDs.
- **Timestamps**: UTC only (`"2024-01-15T10:00:00Z"` or date-only `"2024-01-15"`).
- **Stratified negation** (`not` / `not-join`) supported.
- **Scalar aggregation** (`count`, `count-distinct`, `sum`, `sum-distinct`, `min`, `max`, `:with`) supported.
- **Arithmetic & predicate expressions** (`[(< ?v 100)]`, `[(+ ?a ?b) ?c]`, string/type predicates) supported.
- **Disjunction** (`or` / `or-join`) supported — see [Disjunction](#disjunction) above.
- **User-defined aggregate functions** (`register_aggregate`) usable in `:find` grouping and `:over` window clauses — see [User-Defined Functions](#user-defined-functions) above.
- **User-defined predicate functions** (`register_predicate`) usable in `[(name? ?var)]` `:where` clauses — see [User-Defined Functions](#user-defined-functions) above.
- **Prepared statements** (`db.prepare(str)` → `PreparedQuery`) — parse + plan once, execute many times with named `$slot` bind values — see [Prepared Statements](#prepared-statements-rust-api) above.
