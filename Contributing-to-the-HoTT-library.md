# Information for contributors

1. [Workflow](#workflow)
2. [Practical design choices](#practical)
3. [Style](#style)

## <a name="workflow" /> Workflow: Fork & Pull ##

We mainly work by the “Fork & Pull” model, [as described here](https://help.github.com/articles/using-pull-requests).  Briefly: to contribute, create your own fork of the repository, do your main work there, and issue pull requests when work is ready to be brought into the library.

Direct pushes to the library should be restricted to minor edits, in roughly [the sense of Wikipedia](http://en.wikipedia.org/wiki/Help:Minor_edit): improvements to documentation, typo corrections, etc.

(There are various reasons for preferring the fork/pull workflow.  Firstly, it helps maintain code consistency.  Secondly, it makes it easier for all to keep track of what is being added — it’s easier to survey changes grouped into pull requests than in individual commits.  Thirdly, it means we can make our work in progress as messy and uncertain as we want, while keeping the main library clean and tidy.)

## <a name="practical" /> Practical design choices ##

### Type Classes

We currently use type classes for `IsEquiv` and `IsTrunc`, primarily.  Although not perfect, typeclass resolution should be able to pick up much of the trivial inference automatically.   As of https://github.com/HoTT/HoTT/pull/162, assuming it gets merged, the conventions for `IsTrunc` will be:
* we prefer to do inference with `IsTrunc n A` rather than `IsTrunc n (a = b)`
* we prefer to expand `IsTrunc n (forall a, P a)` into `forall a, IsTrunc n (P a)`, and similarly for other data types (e.g., `IsTrunc n (A * B)` gets transformed to `IsTrunc n A` and `IsTrunc n B`, as a goal)
* due to the desire to use `IsTrunc` rather than `Contr`, we have `Contr` as a notation for `IsTrunc minus_two`, which bottoms out at `Contr_internal`, which is its own typeclass.  Due to a [bug in coq](https://coq.inria.fr/bugs/show_bug.cgi?id=3100), we need to iota-expand some explicit instances of `Contr`, such as `Instance foo : Contr bar := let x := {| center := ... |} in x.` rather than `Instance foo : Contr bar := { center := ... }.`.

(TODO: document more about how we’re using them.)

### Defining higher inductive types

Be careful to avoid Anthony’s inconsistency: make sure that the `match` term appears from outside (according to its type) to make non-trivial use of all arguments.

### Assuming axioms

See [here](Using-the-HoTT-library#wiki-axioms).

### Opacity/transparency

Generally, we avoid making terms opaque (`Qed.` in Coq); almost all definitions are transparent (`Defined.`), to preserve computational content.  Occasionally, terms of hprops are opacified; in principle that can give performance benefits, but it’s not clear how helpful it is in practice.

### Library organisation

The organisation of the library is currently not as clear-cut as it should be.  We hope to improve this soon!

## <a name="style" /> Style ##

### Naming conventions

This is by far the most important group of style guidelines: clear and consistently followed naming conventions make a library much, much more usable.  They’re not followed perfectly so far, but please don’t use that as an excuse for flouting them in ongoing work!

- Types generally get uppercase names, e.g. `IsEquiv f`; other objects get lowercase, e.g. `isequiv_transport`.

- Multiple-word names, especially in lowercase, should be separated with underscores.  (Notable exception: names of types beginning with “is”).

- Where applicable, the order of parts in a lemma name should roughly respect their placement in (the syntax tree of) the goal, from outermost to deepest: for instance, `path_equiv` constructs a path in the type `Equiv f g`, while `isequiv_path_equiv` shows that `path_equiv` is an equivalence.  (In particular, a function that is later shown to be an equivalence should always follow the `my_function`, `isequiv_my_function`, `equiv_my_function` pattern.)

- There are extensive conventions for path-algebra lemmas, documentated in `theories/PathGroupoids.v`. We are also experimenting with using similar conventions for lemmas on equivalences.

### Code documentation

Please try to keep code well-organised and documented!  We seem to be mostly using something like Coqdoc’s format, but this is not completely consistent yet.  Perhaps it will become more so in future?

### Code formatting, etc.

This is far from completely consistent, but please try to roughly follow the style of existing code.  A few specifics:

- Indentation occurs in units of two spaces.

- For objects constructed by tactics, `Proof.` and `Defined.` should be given as individual lines, and the tactic code should be indented.

- Locating the result type of a definition should be made as easy as possible.  To this end, except in one-liners, put the colon at the beginning of a new line — a little ugly, but much more prominent.

- Similarly, in declarations given by explicit definitions, put the `:=` at the start of a new line.  (Indentation for this varies.)

```coq
Definition S1_rectnd_beta_loop (P : Type) (b : P) (l : b = b)
  : ap (S1_rectnd P b l) loop = l.
Proof.
  unfold S1_rectnd.
  refine (cancelL (transport_const loop b) _ _ _).
  refine ((apD_const (S1_rect (fun _ => P) b _) loop)^ @ _).
  refine (S1_rect_beta_loop (fun _ => P) _ _).
Defined.
```

### Commit messages.

Please try to keep commit messages clear and informative.  We don’t currently have a specific preferred convention, but the answers [here](http://stackoverflow.com/questions/43598/suggestions-for-a-good-commit-message-format-guideline) and [here](http://stackoverflow.com/questions/3580013/should-i-use-past-or-present-tense-in-git-commit-messages) (not just the top answers!) give excellent, if varied, advice.  That said, this is a minor point.  Good code with bad commit messages is much better than the reverse!

Some good examples, showing what kind of change was made (additions, updates, fixes), and what material it was on:

- “adapt to the new version of coqtop by disabling the native compiler”
- “Resolved universe inconsistency in Freudenthal.”
- “epis are surjective”

Some bad examples:

- “further progess”  Progress in what files?
- “Bug in [Equivalences.v].”  Was the bug fixed, or just noticed and flagged in comments, or what?
- “asdfjkl”

Additionally, there are scripts in `etc/timing` to track (compile-time) performance changes in the library.  If you are interested in including performance information in your commit message (recommended, but certainly not required!), you can use the following work-flow from the root of the repository after you have made your edits:

```bash
$ git status
$ git add <all files mentioned above which you care to have in the repo>
$ git status
# make sure that there are no .v files mentioned;
# make will try to compile all present .v files,
# and the timing scripts will pick them up
$ ./etc/timing/make-pretty-timmed-diff.sh
$ make
# ensure that make succeeds; make-pretty-timmed-diff.sh will succeed even if some files fail to build 
$ git commit -at ./time-of-build-both.log # pops open an editor
# add lines at the beginning of the commit message,
# leaving at least one blank line before the performance table
```