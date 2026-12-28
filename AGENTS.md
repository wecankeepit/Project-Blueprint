# For coding agents

A small VS Code extension that draws a folder as a tree to edit and writes it out as text. Nothing has to be installed or built to change it, and nothing can be here.

- `src/extension.ts` holds everything. `activate` registers the commands. `getWebviewHtml` returns the page: its CSS, its HTML and its script, all inside one template string,
  so a backtick, a backslash or `${` in there needs care. Below it: scanning a folder, and writing the tree as text.
- In the page's script: `renderTree` and `appendNode` draw, `createChildFile` and its neighbours change the tree, `pushHistory` comes before each change so that undo works.
- Texts go through `t("Chinese", "English")`.
- `package.json` holds the commands' names under `contributes`.
- Change only these two files, as little as the wish needs. Add no package, no web address and no request to one.
