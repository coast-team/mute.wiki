# Setup IDEs
## [Visual Studio Code](https://code.visualstudio.com/)

**Extensions [Ctrl+Shift+x]**
* markdownlint
* Prettier - Code formatter
* TSLint
* vscode-proto3
* npm

**Settings [Ctrl+,]**

```json
{
    "tslint.autoFixOnSave": true,
    "editor.formatOnPaste": false,
    "editor.formatOnSave": true
}
```

## [Atom](https://atom.io/)

**Extensions (mandatory)**
* language-markdown
* linter
* linter-node-markdownlint
* prettier-atom
* linter-tslint
* language-typescript

If you have the atom-beautify extension installed, you have to disable beautification for markdown, CSS, SCSS and typescript, otherwise there will be conflicts.

