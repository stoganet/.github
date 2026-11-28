# .github

Org-wide files for the stoganet org.

- `profile/README.md`: the org profile on GitHub.
- `.github/release-drafter.yml`: the shared release-drafter config. Each repo's workflow loads it with `config-name: .github:release-drafter.yml`.
- `renovate-config.json`: the shared Renovate preset. Every repo extends it:

  ```json
  { "extends": ["local>stoganet/.github:renovate-config"] }
  ```

Validate before committing:

```sh
npx --package renovate renovate-config-validator --strict renovate-config.json
```
