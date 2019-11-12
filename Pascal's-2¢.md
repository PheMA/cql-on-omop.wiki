These are just some unorganized thoughts I had while working on the fringes of the codebase doing minor refactors.

## Perspective

I think about this project as a language application<sup>1</sup> for the CQL language. Specifically, we are building a language translator from the CQL language to OHDSI Circe<sup>2</sup>. 

## Implementation Thoughts

We have the benefit of using pieces of the CQL implementation, so we don't need to generate a parser or design an AST, because we can already use the CQFramework library for that. We have tools to parse high level CQL code, and there is already a specification for the AST (ELM).


## References

1. [Terrence Parr, Language Implementation Patterns](https://pragprog.com/book/tpdsl/language-implementation-patterns)
2. [OHDSI Circe](https://github.com/OHDSI/circe-be)