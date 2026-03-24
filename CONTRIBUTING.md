# Contributing — Dishly

## Branches

Partim sempre de `dev`. Mai es treballa directament sobre `main` ni `dev`.

```
feature/nom-curt      # nova funcionalitat
fix/nom-curt          # correcció de bug
docs/nom-curt         # documentació
refactor/nom-curt     # refactorització sense canvi funcional
test/nom-curt         # afegir o millorar tests
```

### Flux

```
feature/xxx → PR → dev (2 reviews dels leads) → PR → main (release estable)
```

## Commits — Conventional Commits

Format: `tipus: descripció curta en anglès`

```
feat: add allergen alert endpoint
fix: correct gluten mapping in dish service
docs: update API endpoints list
refactor: extract validation logic to utils
test: add unit tests for allergen matching
chore: update dependencies
```

### Tipus permesos

| Prefix | Quan |
|--------|------|
| `feat` | Nova funcionalitat |
| `fix` | Correcció de bug |
| `docs` | Documentació |
| `refactor` | Canvi intern sense canvi funcional |
| `test` | Tests |
| `chore` | Dependències, config, CI/CD |

### Regles

- Sempre en **anglès**
- Primera lletra en **minúscula** després del prefix
- Sense punt final
- Màxim 72 caràcters la primera línia
- Si cal més context, línia en blanc + descripció

## Pull Requests

### Abans d'obrir PR

1. La teva branca està actualitzada amb `dev` (`git pull origin dev`)
2. El codi compila/funciona
3. Has provat el que has fet

### Format del PR

**Títol**: Segueix Conventional Commits (`feat: ...`, `fix: ...`)

**Descripció**:
```
## Què he fet
- Descripció breu dels canvis

## Què he provat
- Com he verificat que funciona
```

### Procés de review

1. Obres PR cap a `dev`
2. Els 2 leads del teu equip es assignen automàticament (CODEOWNERS)
3. Ambdós han d'aprovar
4. Merge a `dev`

## Idioma

- **Codi**: anglès (variables, funcions, classes, comments)
- **Commits**: anglès
- **PRs**: anglès o català
- **Documentació i UI**: català
