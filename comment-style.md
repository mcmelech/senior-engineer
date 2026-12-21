# Comment style

Mandatory in every project; overrides the project's own comment conventions. Applies to comments you write or change, in new and existing files alike. Don't rewrite comments you aren't otherwise touching, and don't add headers to existing files you only edit. Where a linter or doc tool the project runs requires a form (Go doc comments on exported names, pydocstyle), it wins.

Comment only the why the code cannot show: the reason, the risk guarded against, what a value means. Never restate the code. Never leave TODO/FIXME, author tags, dates or banners.

- **File header.** Every new source file opens with one or two sentences in its top-level comment syntax: what the file is, how it runs, its safety facts. `//` in JS/TS, `#` in Python/shell, `<!-- -->` above `<script>` in .html/.vue/.svelte, `/* */` in CSS. Plain JS (`.js`, `.jsx`, `.mjs`, `.cjs`) puts `// @ts-check` above it; TypeScript doesn't. Skip generated files, barrel/index re-exports and style modules.
  `// Listens on 127.0.0.1 only; every API call and file needs the random key from the URL it opens. Nothing is ever written.`
- **Line comments** go above the code: lowercase, no final period, plain words, often "claim: reason". In JSX markup `{/* … */}`; between props inside a tag, `//`.
  `// server first: in old servers, #general has the same id as the server itself`
- **Longer explanations** (two or more lines, or a function's contract): full sentences, capitalized, with periods, wrapped at about 120 characters onto new comment lines.
  `// Plain fetch, never api(): that one adds your token, and the CDN doesn't need it.`
  `// 'gone' = deleted on Discord (404); 'kept' = refused (403) or redirected off the CDN, so maybe downloadable later.`
- **Trailing comments:** a constant's meaning or unit, or one line's reason.
  `const RENAME_TRIES = 14; // 50 ms doubling, at most 1 s a wait: about 10 s in all`
- **Sections** in a long file: `// ---- names and pictures`; in CSS `/* ---- name */` (lowercase).
- **Types:** the language's native form, kept short. Plain JS: one-line JSDoc (`/** @param {string} id @param {number} n */`), `@typedef` blocks at the top, a few words after the type (`@property {string} [stateFile] progress file, so a crashed run resumes`), inline casts (`/** @type {HTMLElement} */ (el)`), a sentence only when name and types don't say what it does. TypeScript: its own type syntax, JSDoc only for a description. Python: type hints, docstrings only for public contracts.
- **CSS:** `/* lowercase phrase */` above a block, naming the section or the reason (also inside template-literal CSS-in-JS): `/* --accent is under 3:1 on the card; this blue matches the field's focus ring */`. Multi-line reasons follow "Longer explanations". **HTML:** `<!-- -->` only for a non-obvious layout choice.
- **Tests:** one line above each case with the scenario in plain words (`// the token dies on the 10th delete: DM (3) and group (2) are done, the server is 4 deep`). Group them with `// ---- section` lines.
- **Shortcuts** with a known limit: `// shortcut: <the limit>; <when to upgrade>`, e.g. `// shortcut: no Range requests, so a long video can't be seeked before it has loaded; add them if that matters`.
- **Words:** the behavior the user sees, in the product's terms (Stop, a save, the plan). Compare to the platform imitated where it helps ("like Discord"). Name the attack a guard stops ("stops DNS rebinding: …").
- **Other languages:** same shape, that language's comment syntax and doc format.
