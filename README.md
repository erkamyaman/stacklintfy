# stacklintfy

GitHub App that lints each layer of a stacked pull request and (planned) posts one stack summary comment.

> [!IMPORTANT]
> **No crypto token.** This project has no coin or token, and never will. Any token using its name or mine (for example on pump.fun) is not mine: I did not create it, I don't endorse it, and I take no money from it. Don't buy it.

## Status

- Check run per PR from size rules (`src/lint-layer.ts`).
- The `stack` webhook object is only logged. Its shape is undocumented in the overview docs; read the logged payload before using it.

## Configure

Add `.github/stacklintfy.yml` to a repo to change the limits. Both fields are optional.

```yaml
maxChangedLines: 400
maxChangedFiles: 20
```

The app needs the **Contents: read** permission to read this file. Without it the defaults apply.

## Run

```sh
pnpm install
cp .env.example .env
pnpm test
pnpm build && pnpm start
```
