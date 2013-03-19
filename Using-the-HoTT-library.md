# Using the HoTT library

## Path-algebra

The library provides various lemmas and tactics for doing path-algebra.  These are currently documented in `theories/PathGroupoids.v`.

## Additional axioms

The HoTT library defines several the statements of additional axioms over Coq’s base theory — functional extensionality, univalence, HIT’s — but does not automatically assume them, so you can safely import the library even if you wish to work in just the bare theory of Coq.

The axioms are implemented using type classes, so (usually) one should never have to refer to witnesses explicitly: the type class mechanism should invoke them automagically when necessary.

If you want to assume the axioms, there are (at least) two good ways to do so, and one common pitfall to avoid.

  1. Use sections to explicitly delimit the places where you assume these axioms.  For instance, if you have some theorems depending on functional extensionality, write

  ```coq
  Section SomeGreatTheorems.
  Context `{Funext}.
  
  Theorem theorem1 : Statement1.
  (* … *)
    
  End SomeGreatTheorems.
  ```

  Then within this section, `Funext` will be available, but when you end the section, any theorems using it will be generalized to the form `theorem1 : Funext -> Statement1`, and in particular will be exported in this form.

  This is the approach taken in the library.

  (If you experience problems with type classes, it may be helpful to name your witness by writing e.g. `Context '{funext_axiom : Funext}`.)

  2. If you wish to assume the axiom outright, use

  ```coq
  Require Import FunextAxiom.
  ```

  This will provide a witness `funext_axiom : Funext`, which should normally be found automatically by the type class mechanism.

  3. **What *not* to do.**  Do *not* assume the axiom outright by starting your file with `Axiom my_funext_axiom : Funext`, or `Context '{Funext}`, or anything like this.  The problem is that if two different files do this, and then a third file imports them both, it ends up with two different witnesses for `Funext`, not definitionally equal; and so derived objects that should be equal may fail to be so because they use different witnesses.

