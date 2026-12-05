# Literal Context

Syntax highlighting for HTML, CSS, JavaScript, Python and SQL inside string literals.

Wrap the code in a string with a pair of marker comments, and the extension highlights it as the language you named.

> [!NOTE]
> ### About the VS Code Marketplace
>
> I spent a considerable amount of time trying to publish this extension to the official VS Code Marketplace, but eventually gave up.
>
> Not because of the extension itself, but because dealing with Microsoft's account registration, Azure DevOps, authentication, and publishing procedures turned out to be a project of its own. After several attempts, I decided my time was better spent building things rather than fighting Microsoft's bureaucracy.
>
> So, for now, Literal Context is available here on GitHub.
>
> This project is released under the **MIT License**. You're free to use, modify, fork, and redistribute it under the terms of that license.
>
> If you'd like to publish this extension on the VS Code Marketplace under your own publisher name, you're absolutely welcome to do so. I have no problem with that whatsoever. In fact, I'd appreciate it!
>
> At least someone would get it published!

```js
const page = `<!-- region html -->
<div class="card">
    <h1>Hello</h1>
</div>
<!-- endregion html -->`;

const query = `-- region sql
SELECT id, name FROM users WHERE id = 1;
-- endregion sql`;
```

## Features

- Highlights HTML, CSS, JavaScript, Python and SQL inside strings, using each language's own grammar.
- Every language accepts its common names, so `js`, `mjs`, `cjs` and `javascript` all work.
- Works in JavaScript, JSX, TypeScript, TSX and Python files.
- Snippets insert a region/endregion pair with the cursor in between.

## Usage

1. Put a `region` marker on the first line inside a multi-line string.
2. Write your embedded code.
3. Close it with the matching `endregion` marker.

Everything between the markers is highlighted using that language's grammar.

```ts
const stylesheet = `/* region css */
.card { display: flex; gap: 1rem; }
/* endregion css */`;
```

```python
query = """# region sql
SELECT id, name FROM users WHERE id = 1;
# endregion sql"""
```

> In the Python example the SQL markers must use SQL's own comment styles (`/* ... */` or `--`), so write `-- region sql` rather than `# region sql`.

### Marker format

A marker is a comment, a keyword and a language name:

```
<comment> region <name>
<comment> endregion <name>
```

- The comment style depends on the language (see the table below).
- `<name>` can be any of the names listed for that language. The endregion marker can use a different name from the region marker, as long as both belong to the same language.
- Use the same comment style for the region and endregion markers.
- Whitespace between the comment, the keyword and the name is flexible.

## Supported languages

| Language   | Names                                            | Comment style |
| ---------- | ------------------------------------------------ | ------------- |
| HTML       | `html`, `xhtml`                                  | HTML comment  |
| CSS        | `css`                                            | Block         |
| JavaScript | `js`, `javascript`, `jsx`, `mjs`, `cjs`          | Block or `//` |
| SQL        | `sql`, `pgsql`, `postgres`, `postgresql`, `tsql` | Block or `--` |
| Python     | `python`, `py`, `gyp`, `ipython`                 | `#`           |

### Comment styles

| Style        | Region / endregion markers                         |
| ------------ | -------------------------------------------------- |
| HTML comment | `<!-- region NAME -->` / `<!-- endregion NAME -->` |
| Block        | `/* region NAME */` / `/* endregion NAME */`       |
| `//`         | `// region NAME` / `// endregion NAME`             |
| `--`         | `-- region NAME` / `-- endregion NAME`             |
| `#`          | `# region NAME` / `# endregion NAME`               |

Languages marked "Block or `//`" accept either style, and languages marked "Block or `--`" accept a block comment or `--`.

### Grammar requirements

Highlighting uses the grammars installed in your VS Code. All five languages above are built in, so no extra extensions are needed.

## Where it works

The markers are recognised inside string literals of these host languages:

JavaScript, JSX, TypeScript, TSX and Python.

Highlighting needs a string that can span several lines, such as:

- JavaScript / TypeScript template literals
- Python triple-quoted strings

A regular `"..."` string ends at the end of the line, so a region/endregion pair cannot span it.

## Snippets

Snippets insert a region/endregion pair with the cursor in between. Every language has two prefixes for each of its names:

- `h<name>`, such as `hjs`, `hmjs` or `hpython`
- `ctx-<name>`, such as `ctx-js`, `ctx-mjs` or `ctx-python`

JavaScript and SQL also have a line-comment variant. Add `-line` to the prefix, such as `hjs-line` or `hsql-line`.

| Prefix                      | Inserts                  |
| --------------------------- | ------------------------ |
| `hhtml`, `ctx-html`         | HTML block               |
| `hcss`, `ctx-css`           | CSS block                |
| `hjs`, `ctx-js`             | JavaScript block         |
| `hjs-line`, `ctx-js-line`   | JavaScript line comments |
| `hsql`, `ctx-sql`           | SQL block                |
| `hsql-line`, `ctx-sql-line` | SQL line comments        |
| `hpy`, `hpython`, `ctx-py`  | Python block             |

The inserted marker always uses the language's main name (`hmjs` inserts `region js`).

Snippets are available in JavaScript, JSX, TypeScript, TSX and Python files.

## Development

1. Clone the repository and open the folder in VS Code.
2. Start an Extension Development Host in one of two ways:
    - Press `F5`. This needs a `.vscode/launch.json` with an `extensionHost` configuration.
    - Or run this from the extension folder (pass a file such as `test.js`, otherwise the new window opens with an empty untitled editor):

        ```bash
        code --new-window --extensionDevelopmentPath="$PWD" test.js
        ```

3. In the new window, open a file with an example from this README. The title bar should say `[Extension Development Host]`.
4. Use `Developer: Inspect Editor Tokens and Scopes` to check the scope stack inside a block. After changing a grammar file, run `Developer: Reload Window`.

To build an installable package:

```bash
npx @vscode/vsce package
```

Then use `Extensions: Install from VSIX…` in VS Code.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
