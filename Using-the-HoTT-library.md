# Using the HoTT library

- [Path algebra](#path-algebra)
- [Assuming axioms](#axioms)

## Path-algebra <a name="path-algebra" />

The library provides various lemmas and tactics for doing path-algebra.  These are currently documented in `theories/PathGroupoids.v`.

## Assuming axioms <a name="axioms" />

The HoTT library defines several the statements of additional axioms over Coq’s base theory — functional extensionality, univalence, HIT’s — but does not automatically assume them, so you can safely import the library even if you wish to work in just the bare theory of Coq.

The axioms are implemented using type classes, so (usually) one should never have to refer to witnesses explicitly: the type class mechanism should invoke them automagically when necessary.  Type class instances are usually implicit arguments to functions, so there should be no need to pass them around by hand in any case.  If you should find yourself needing to give a type class instance as an explicit argument, you can write `_` to instruct Coq to find the instance automatically as it usually does.

If you want to assume the axioms, there are (at least) two good ways to do so, and one common pitfall to avoid.

  1. Use sections to explicitly delimit the places where you assume these axioms.  For instance, if you have some theorems depending on functional extensionality, write

  ```coq
  Section SomeGreatTheorems.
  Context `{Funext}.
  
  Theorem theorem1 : Statement1.
  (* … *)
    
  End SomeGreatTheorems.
  ```

  Then within this section, `Funext` will be available, but when you end the section, any theorems using it will be generalized to the form `theorem1 : Funext -> Statement1`, and in particular will be exported in this form.  The axiom witness will be an implicit argument, so for the most part you will not need to refer to it; it should get automatically filled in as long as `theorem1` is only used in another context where the same axiom is available.

  This is the approach taken in the library.

  One thing to be aware of, if you take this route, is that Coq automatically chooses a name for the witness of axioms assumed "namelessly" in this way.  Its names usually start with `H` and go on to `H0`, etc.  This may cause naming conflicts if you're in the habit of also using `H` for your personal hypotheses (e.g. via `intros H`).  One solution is to never name anything `H` by hand; another is to name the typeclass witness differently, by writing e.g. ``Context `{funext_axiom : Funext}``.  (You should also 

  2. If you wish to assume the axiom outright, use

  ```coq
  Require Import FunextAxiom.
  ```

  This will provide a witness `funext_axiom : Funext`, which should normally be found automatically by the type class mechanism.  There is an analogous file `UnivalenceAxiom`.

  3. **What *not* to do.**  Do *not* assume the axiom outright by starting your file with `Axiom my_funext_axiom : Funext`, or ``Context `{Funext}``, or anything like this.  The problem is that if two different files do this, and then a third file imports them both, it ends up with two different witnesses for `Funext`, not definitionally equal; and so derived objects that should be equal may fail to be so because they use different witnesses.

### Universe-polymorphic axioms.

If you use approach 2 above — assuming axioms outright — then your axioms will be universe-polymorphic, without any difficulties (hopefully).

However, if you use approach 1, then the axiom witnesses will be local variables, and hence monomorphic.  This can lead universe inconsistencies when using an axiom at multiple universe levels within a single theorem.  At the moment, our best solution to this is to assume multiple witnesses (e.g. `Context {funext_axiom : Funext} {funext_axiom_large : Funext}.`) and explicitly pass them in by hand according to which is required.  Yes, this is rather inconvenient!