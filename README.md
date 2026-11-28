# .github

Org-wide files for the stoganet org.

- `profile/README.md`: the org profile on GitHub.
- `renovate-config.json`: the shared Renovate preset. Every repo extends it:

  ```json
  { "extends": ["local>stoganet/.github:renovate-config"] }
  ```

Validate before committing:

```sh
npx --package renovate renovate-config-validator --strict renovate-config.json
```
