These are just some unorganized thoughts I had while working on the fringes of the codebase doing minor refactoring. They are also heavily biased by my work on [PhEx](https://github.com/PheMA/phex).

## Perspective

I think about this project as a language application<sup>1</sup> for the CQL language. Specifically, we are building a language translator from the CQL language to OHDSI Circe<sup>2</sup>. 

## Implementation Thoughts

We have the benefit of using pieces of the CQL implementation, so we don't need to generate a parser or design an AST, because we can already use the CQFramework libraries for that. We have tools to parse high level CQL code, and there is already a specification for the AST (ELM). We also have access to the Circe library, which provides domain objects for representing OHDSI cohort criteria.

### High Level Design

Essentially, all we need to do is recursively walk the AST (ELM) and translate each node into the corresponding Circe criteria where possible. This is a significant over simplification, as there isn't a one to one mapping between the ELM and Circe. We will inevitably need to do some AST pattern matching, because multi-node subtrees of the ELM likely map to a single Circe construct. While we are walking the tree, we will probably also need to keep a global `Environment` to keep track of symbols and other global (and potentially also scoped) information.

A more complicated, and also more common in the Java/ANTLR world, is to build a _visitor_ to use for tree walking. We could consider this approach, but since our pipeline of operations on the AST is quite short, this might be an overkill. However, one possible benefit of this approach is that we can use ANTLR to generate some of this code for us.

### Library vs Application

Initially, we implemented the translator as an application with a static `main` function. This absolutely made sense at the time, but introduced some complexities when trying to use the translator as a library in PhEx. In my opinion, we should build the translator as a library that can be used as a regular Maven dependency, with a well-designed modular API. I've done some refactoring in this direction, but I think it would be good to decide on who we want the library consumers to be, and what we want our public API to look like in the short and medium term.

That said, I still think it makes sense to have static `main` function to enable running the translator as a cli application. The `main` function should just make use of the library, and the library shouldn't make any assumptions about how or where it is running (e.g. shouldn't assume a static context).

### Serialization

At the moment we are manually constructing JSON strings using Java `String` functions in several places. This is error prone, difficult to maintain, and makes working with Circe objects more difficult than necessary. In my opinion, we should use existing libraries like Jackson to (optionally) do serialization at the boundaries of our library. In fact, the Circe domain objects already have Jackson annotations (e.g. [`Observation`](https://github.com/OHDSI/circe-be/blob/2096436461c8bc1fcaf4b9535886abf68efa16f0/src/main/java/org/ohdsi/circe/cohortdefinition/Observation.java)).

Unfortunately, it seems that the OHDSI WebAPI expects stringified JSON payloads in some instances, but this is still possible to implement using Jackson [custom serialization](https://stackoverflow.com/a/12046979) (or possibly a special annotation, I haven't checked).

## Disclaimer

I don't yet have a detailed understanding of how cohort definitions are represented in Circe. Specifically, I have not finished reading the book chapter<sup>3</sup> and I haven't looked at the code<sup>2</sup> in detail yet. Therefore, there is a chance that everything I said above could be totally invalid. If so, my apologies.

### Questions

As a result of my incomplete understanding, I don't have a good idea of how CQL libraries should map to OHDSI cohort entry and exit events. Hopefully once I have better knowledge of the Circe conceptual model (see disclaimer), I'll have some ideas on this.

**EDIT:** Another important question that just came to mind is how we map the data model specified in the library to the OMOP data model. Which data models do we want to support?

## Resources

- [Circe docs](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:software:circe)
- Poster about converting PheKB phenotypes to Circe [[abstract](https://www.ohdsi.org/web/wiki/lib/exe/fetch.php?media=resources:ohdsi_poster_levine_2015.pdf)] [[poster](https://www.ohdsi.org/web/wiki/lib/exe/fetch.php?media=resources:emerge_phenotyping_with_circe.pdf)]
- Paper about the [effect of vocabulary mapping for conditions on phenotype cohorts](https://academic.oup.com/jamia/article/25/12/1618/5159502)
- [Circe discussion on OHDSI forums](https://forums.ohdsi.org/search?q=circe)


## References

1. [Terrence Parr, Language Implementation Patterns](https://pragprog.com/book/tpdsl/language-implementation-patterns)
2. [OHDSI Circe GitHub](https://github.com/OHDSI/circe-be)
3. [OHDSI Book chapter on Defining Cohorts](https://ohdsi.github.io/TheBookOfOhdsi/Cohorts.html)