This is a note for maintainers of this repo.

To update the library to a new version of coq we need to:
1. Update the `coq-HoTT` submodule to the latest released version of Coq
2. Update the `etc/coq-dpdgraph` submodule to latest version
3. Update opam file to latest released version of coq
4. Update CI coq version
5. Push a tag on the HoTT repo
6. Update opam-coq-archive