# varn-grammar

TextMate grammar for [Varn](https://github.com/varn-lang/varn), scope `source.vn`.

- `grammars/vn.tmLanguage.json`: the grammar. Synced daily by `.github/workflows/sync.yml` from the
  [VS Code extension](https://github.com/varn-lang/vscode), which is its source of truth.
- `samples/`: real Varn programs (Apache-2.0, from the main repository) used as highlighting fixtures.

This repository exists as the stand-alone, Apache-2.0 grammar that
[GitHub Linguist](https://github.com/github-linguist/linguist) requires as a
submodule (`script/add-grammar`). Linguist submission is blocked on adoption,
not on this grammar; see the extension's `LINGUIST.md`.

## Use

Any editor that loads TextMate grammars (VS Code, Sublime Text, Zed, Shiki, bat) can use
`grammars/vn.tmLanguage.json` directly. With Shiki:

```ts
import grammar from "./grammars/vn.tmLanguage.json";
await highlighter.loadLanguage({ ...grammar, name: "varn", aliases: ["vn"] });
```

Licensed under Apache-2.0.
