# Contributing

Thank you for checking out **Egg2Video**!

## Workflow

1. Fork the repository and create a feature branch (`git checkout -b feat/short-description`).
2. Copy the relevant `.env.example` template(s) for local configuration — never commit real secrets or `.env` files.
3. Make focused, well-scoped changes and follow the formatting defaults in `.editorconfig`.
4. Run the verification checks below before opening a pull request.
5. Use clear [Conventional Commit](https://www.conventionalcommits.org/) messages (e.g., `feat:`, `fix:`, `docs:`, `ci:`).

## Local Verification

```bash
# Syntax check across Python modules
python -m compileall -q data evaluation models pipelines scripts training utils
```

## Pull Requests

Fill out the PR checklist with what changed and how you verified it.
