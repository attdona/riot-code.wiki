## General

This vscode extension is written in Typescript following the coding conventions:

- lines ends with semi-colon;
- trimmed trailing whitespaces;
- single quoted strings

## vscode settings

This is the relevant subset of `settings.json` vscode configuration related to code formatting:

```
{
    "editor.rulers": [
        80,
        120
    ],
    "vetur.format.defaultFormatter.js": "vscode-typescript",
    "vetur.format.defaultFormatter.html": "js-beautify-html",
    "javascript.format.insertSpaceBeforeFunctionParenthesis": true,
    "prettier.disableLanguages": [

    ],
    "prettier.eslintIntegration": true,
    "prettier.singleQuote": true,
    "prettier.trailingComma": "all",
    "prettier.arrowParens": "always",
    "files.trimTrailingWhitespace": true,
    "vetur.format.defaultFormatter.ts": "vscode-typescript",
    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true,
    },
 }
```