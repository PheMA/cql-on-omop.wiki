These are just some unorganized thoughts I had while working on the fringes of the codebase doing minor refactors.

## Perspective

I think about this project as a language application<sup>1</sup> for the CQL language. Specifically, we are building a language translator from the CQL language to OHDSI Circe<sup>2</sup>. 

## Implementation Thoughts

We have the benefit of using pieces of the CQL implementation, so we don't need to generate a parser or design an AST, because we can already use the CQFramework libraries for that. We have tools to parse high level CQL code, and there is already a specification for the AST (ELM).

## Resources

- [Circe docs](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:software:circe)
- Poster about converting PheKB phenotypes to Circe [[abstract](https://www.ohdsi.org/web/wiki/lib/exe/fetch.php?media=resources:ohdsi_poster_levine_2015.pdf)] [[poster](https://www.ohdsi.org/web/wiki/lib/exe/fetch.php?media=resources:emerge_phenotyping_with_circe.pdf)]
- Paper about the [effect of vocabulary mapping for conditions on phenotype cohorts](https://academic.oup.com/jamia/article/25/12/1618/5159502)
- [Circe discussion on OHDSI forums](https://forums.ohdsi.org/search?q=circe)


## References

1. [Terrence Parr, Language Implementation Patterns](https://pragprog.com/book/tpdsl/language-implementation-patterns)
2. [OHDSI Circe GitHub](https://github.com/OHDSI/circe-be)