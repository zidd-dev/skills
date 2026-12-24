---
name: ui-kit-lint-rule
description: Turns a UI kit usage or placement rule into an ESLint rule with a fix-it error message and tests. Use when adding or changing a UI kit component that has a rule about where or how it may be used (for example "DetailsButton only in Inspector.Header", "no raw button elements in pages", "never import ui-kit internals"), when agents keep making the same UI kit mistake, or when asked to enforce a UI convention with lint instead of a CLAUDE.md note. Handles compound components like <Sidebar.Footer> and import aliases.
---

# UI kit lint rule

Lint catches a mistake on every run; a CLAUDE.md note works only if the agent remembers it. Move a UI kit convention into lint whenever it is visible in the code.

## Checklist

```
- [ ] 1. Rule is code-visible (else keep it in docs and stop)
- [ ] 2. Existing ESLint config read
- [ ] 3. Rule stated in one sentence
- [ ] 4. Lightest mechanism that covers every way the kit is written
- [ ] 5. Error message says the fix
- [ ] 6. Scoped to app code; kit source ignored
- [ ] 7. Tests written, and shown to fail when the rule is broken
- [ ] 8. `npm run lint` and `npm test` pass on the whole repo
- [ ] 9. One line in docs/lint-rules.md
```

**1. Code-visible.** Lint sees one file: imports, tag names, JSX nesting, props. It cannot see runtime data, the screen, or what a component in another file renders.

**2. Read the config.** In flat config a later block with the same rule key replaces the earlier one, so add new selectors to the existing `no-restricted-syntax` array and new rules to the existing local plugin.

**3. One sentence:** component, wrong place, right place. "DetailsButton must not be inside Inspector.Filter or Inspector.Footer; it belongs in Inspector.Header."

**4. Pick the mechanism.** First grep how app code writes the kit: flat (`<InspectorFilter>`), compound (`<Inspector.Filter>`), aliased (`import { Inspector as Panel }`), namespace (`import * as Kit`).

| The rule is about | And the kit is written | Use |
|---|---|---|
| An import path | any way | `no-restricted-imports` with `patterns` |
| A tag, or a tag inside a tag | flat and/or compound, never aliased | `no-restricted-syntax` selector |
| A tag, or a tag inside a tag | with aliases or namespace imports | Local custom rule (see below) |

**5. Message = the fix.** Name the component, the wrong place, the right place, and a short reason. An agent must be able to fix the code from the message alone.
Good: `DetailsButton cannot go in <Inspector.Filter>. Move it into <Inspector.Header>.` Bad: `Invalid placement.`

**6. Scope.** `files: ["src/**/*.{js,jsx}"]`, `ignores: ["src/ui-kit/**"]` (the kit itself renders raw button elements).

**7. Tests.**
- Custom rule: `RuleTester` (with `node:test`, set `RuleTester.describe/it/itOnly`). Cover flat and compound forms, nesting through a `<div>`, JSX passed in a prop, an alias, a namespace import, and a same-named component not from the kit (must pass).
- Selector or import rule: lint fixture snippets with the real config through the `ESLint` class, and keep only the kit rules' messages (fixtures trip unrelated rules like `no-unused-vars`).
- Break the rule once on purpose, see a test fail, restore it.

**8. Run everything.** Many existing violations: report the count and ask before adding disables.

**9. Record** rule id, the sentence, and why in `docs/lint-rules.md`. Don't keep a CLAUDE.md note for what lint now enforces.

## Compound components and aliases

**Selector, flat and compound forms** (any depth; `:matches` takes either spelling):

```js
const IN_SLOT = (slot) =>
  `JSXElement:matches([openingElement.name.name='Inspector${slot}'],` +
  `[openingElement.name.object.name='Inspector'][openingElement.name.property.name='${slot}'])`;

{ selector: `${IN_SLOT("Footer")} JSXElement[openingElement.name.name='Input']`,
  message: "Input cannot go in the Inspector footer. Put it in <Inspector.Filter>." }
```

Use a space (descendant), not `>`: JSX text and `{}` sit between parent and child. This selector still misses `<Panel.Footer>` and `<Kit.Input>`.

**Custom rule, all forms.** Resolve every tag back to the kit's own compound name, then compare names:

```js
const KIT = /(^|\/)ui-kit(\/index(\.jsx?)?)?$/;
const FLAT = { InspectorFilter: "Inspector.Filter", InspectorFooter: "Inspector.Footer", InspectorHeader: "Inspector.Header" };

create(context) {
  const named = new Map(), namespaces = new Set();
  const parts = (n) => n.type === "JSXIdentifier" ? [n.name]
    : n.type === "JSXMemberExpression" ? [...parts(n.object), n.property.name] : [];
  function kitName(el) { // <Panel.Filter>, <Kit.Inspector.Filter>, <InspectorFilter> -> "Inspector.Filter"
    let [head, ...rest] = parts(el.openingElement.name);
    if (namespaces.has(head)) [head, ...rest] = rest;
    else if (named.has(head)) head = named.get(head);
    else return null; // not from the kit
    if (!head) return null;
    const name = [head, ...rest].join(".");
    return FLAT[name] ?? name;
  }
  return {
    ImportDeclaration(node) {
      if (!KIT.test(node.source.value)) return;
      for (const s of node.specifiers) {
        if (s.type === "ImportNamespaceSpecifier") namespaces.add(s.local.name);
        if (s.type === "ImportSpecifier") named.set(s.local.name, s.imported.name ?? s.imported.value);
      }
    },
    JSXElement(node) {
      if (kitName(node) !== "DetailsButton") return;
      const slot = context.sourceCode.getAncestors(node).reverse()
        .filter((a) => a.type === "JSXElement").map(kitName)
        .find((n) => n?.startsWith("Inspector.")); // nearest slot decides
      if (slot && slot !== "Inspector.Header")
        context.report({ node: node.openingElement, messageId: "wrongSlot", data: { slot } });
    },
  };
}
```

For another compound kit (`Sidebar.Header/Body/Footer`), change `FLAT`, the `startsWith` prefix and the allowed slot. Register the rule in a local plugin (`eslint-rules/index.js` exporting `{ rules }`) and enable it as `"ui-kit/<rule-name>": "error"`.

## Known limits

- A wrapper component defined elsewhere (`<Actions />` that renders `DetailsButton`) is not seen.
- A component outside every slot is not reported; only a wrong slot is.
- Use `error`, not `warn` (agents skip warnings). No autofix for moving JSX between slots.
