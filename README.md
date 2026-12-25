# pre-commit-npm

A [pre-commit](https://pre-commit.com/) hook for running [npm](https://www.npmjs.com/).

## Usage

The hook runs `npm`, you need to supply `args` to do your stuff

Example usage:

```yaml
repos:
  - repo: https://github.com/fox1e-dev/pre-commit-npm
    rev: v0.1.0
    hooks:
      - id: npm
        name: npm ci
        args: ["ci"]
      - id: npm
        name: npm run check
        args: ["run", "check"]
      - id: npm
        name: npm run docs:check
        args: ["run", "docs:check"]
      - id: npm
        name: npm run build
        args: ["run", "build"]
      - id: npm
        name: npm run audit
        args: ["run", "audit"]
```
