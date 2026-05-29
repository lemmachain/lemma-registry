# lemma-registry — Package Registry TODO

> Package registry at registry.lemma.network (like npmjs.com / crates.io)

## Backend (Rust)
- [ ] REST API (axum)
- [ ] Authentication (lemma login / API keys)
- [ ] Publish endpoint (upload package, validate, store)
- [ ] Search endpoint (full-text search by name, description)
- [ ] Download endpoint (fetch package by name@version)
- [ ] Package validation (source code required, safety analysis on publish)
- [ ] Semantic versioning enforcement
- [ ] Immutable versions (once published, can't change)
- [ ] PostgreSQL storage (packages, versions, authors, downloads)
- [ ] Package storage (S3 or local filesystem)
- [ ] Dependency graph resolution

## Frontend
- [ ] Searchable index of libraries
- [ ] Package detail page (source, safety score, downloads, dependents, version history)
- [ ] Audit badges for audited libraries
- [ ] Dependency graph visualization
- [ ] User profile / published packages

## CLI Integration
- [ ] `lemma add @author/package` → downloads from registry
- [ ] `lemma publish` → uploads to registry
- [ ] `lemma login` → authenticate
- [ ] `lemma update` → update dependencies
