# Documentation maintenance

## Purpose

This `docs/` tree exists so that future contributors and agents can avoid re-deriving the repository's behaviour from source. Keep it accurate when the corresponding production code changes.

## Ownership

The project maintainers own the `docs/` tree, alongside the root documents. The master index and its catalogue are the entry point.

## When to update which document

| Change in the repository | Documents to revise |
|--------------------------|---------------------|
| A new or changed endpoint, status code, or JSON field | [api-reference/](./api-reference/INDEX.md), [api-usage-examples.md](./api-usage-examples.md), [data-model.md](./data-model.md), [invariants.md](./invariants.md) |
| A new component, page, or route | [components/presentation.md](./components/presentation.md), [repository-structure.md](./repository-structure.md), the relevant behaviour file |
| A change to the service classification logic | [components/application-services.md](./components/application-services.md), [flows/player-count-retrieval.md](./flows/player-count-retrieval.md), [error-handling.md](./error-handling.md) |
| A new or changed configuration key | [configuration.md](./configuration.md), [invariants.md](./invariants.md), [quick-start.md](./quick-start.md) |
| A new client script or asset | [components/client-assets.md](./components/client-assets.md) |
| A new package or project | [dependencies.md](./dependencies.md), [repository-structure.md](./repository-structure.md) |
| A change to a workflow or release process | [build-and-deployment.md](./build-and-deployment.md) |
| A change to caching or its expiry | [state-and-persistence.md](./state-and-persistence.md), [architecture.md](./architecture.md) |
| A change to tests | [testing.md](./testing.md), [invariants.md](./invariants.md) |
| A resolved ambiguity | [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md) |

The repository's contribution guidelines already require revising the documentation when functionality changes; this table makes the mapping concrete.

## The README `Documentation` section

The root `README.md` carries a `## 📚 Documentation` section that indexes this tree. When the set of principal resources changes, update that section so its resource table still names the most useful entry points (the index, the API reference, the quick start, and the architecture deep dive).

## Verification

- Keep every relative link inside `docs/` and to the repository root valid. The links are written relative to the document that contains them.
- Keep the master index catalogue in step with the actual files: every file under `docs/` should be listed with a one-line description.
- Run the leak-prevention checks before committing: `docs/` must contain no credentials, personal data, machine-specific paths, or references to the local work directory.

## Style

- kebab-case file names.
- Sentence-case headings.
- Backticked code symbols with enough namespace or path to be unambiguous.
- Prefer tables and Mermaid diagrams over long prose.
- State evidence: name the file, symbol, or configuration key that supports a claim.

## Related documents

- [INDEX.md](./INDEX.md)
- [repository-overview.md](./repository-overview.md)
- [change-guide.md](./change-guide.md)