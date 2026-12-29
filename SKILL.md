---
name: aubreypwd-coding-standards
description: Use for every response or task that writes, edits, reviews, refactors, formats, or generates code in PHP, JavaScript, CSS, HTML, or any other language. Inspect project standards first, then strictly validate every code fragment—including chat examples, plans, diffs, CLI output, and UI responses—against WordPress Coding Standards and Aubrey Portwood's exact documentation, whitespace, interpolation, function-call, and Inline Temp rules.
---

# Aubrey Portwood's Personal Coding Standards

Use this skill whenever writing, reviewing, refactoring, or formatting code.

## Default documentation behavior

Do not ask whether to write DocBlocks or JSDoc. Create new documentation blocks only when the user explicitly requests them for the task. Otherwise, leave new declarations undocumented; existing blocks elsewhere in the project, the WordPress baseline, and documented examples do not authorize new blocks. This applies to function, method, class, property, constant, file, and hook documentation and equivalent declaration documentation in other languages.

Preserve existing documentation blocks and update them whenever changes to the code they document require it. Do not delete them merely because new blocks are opt-in. Apply the full documentation standards below when maintaining existing blocks or creating explicitly requested ones. Useful ordinary code comments remain subject to their existing rules.

Explicit project documentation requirements retain their precedence. If they require new blocks that the user has not requested, report the specific conflict and resolve it with the user before creating those blocks; do not silently infer authorization from tooling or existing documentation.

## Always-on code output rule

Before producing any response that contains meaningful code, ask internally: **Am I writing code right now?** If the answer is yes, apply this skill before generating the code, even when the code is only:

- an example or snippet in a normal chat response;
- pseudocode, a plan, a diff, or a patch;
- a command, configuration fragment, or generated file body;
- an error correction or explanation that includes replacement code; or
- output shown in a CLI, IDE, web, or other user interface rather than written to a project file.

Do not output generic illustrative code and assume these standards apply only to file edits. Every code fragment must pass the same standards workflow and compliance gate.

## Required workflow

Do not treat these standards as a loose checklist. Complete this workflow before presenting code as standards-compliant:

1. Discover the project rules, enforced tooling, and target language/runtime version.
2. Read the applicable WordPress Coding Standards. Read the inline documentation reference when maintaining existing documentation or creating explicitly requested documentation; its requirements do not authorize new blocks by default.
3. Read `references/good-examples.md` for positive code shapes and `references/bad-examples.md` for reject patterns.
4. Apply Aubrey's explicit overrides only where they are stated below.
5. Generate the code.
6. Run the compliance gate in section 4. Correct every failure before presenting the result.

If a check cannot be completed, state the unresolved compatibility or standards question. Do not claim that the code follows these standards based on a partial review.

Do not present code that fails any applicable check. Revise it before showing it; if the check cannot be resolved without project information or user direction, stop before generating the code and state what is missing.

## 1. Discover the project's standard first

Before editing code, inspect the repository for its actual standards:

1. Read applicable `AGENTS.md`, `CONTRIBUTING.md`, `README` guidance, and project documentation.
2. Inspect formatter, linter, type-checker, compiler, and test configuration.
3. Inspect `package.json`, Composer files, build configuration, CI configuration, and language/runtime versions.
4. Read representative nearby source files to identify repeated conventions, but treat inferred patterns as evidence rather than authoritative rules.
5. Identify which rules apply to the files being changed.

Explicit project instructions and enforced configuration take priority over this skill. If two credible project sources conflict, report the sources and affected decision, then ask the user before making the disputed change. Do not silently override a local standard.

When the project does not settle a decision, read the relevant local WordPress reference in `references/` and apply the personal overrides below. The local references are snapshots; their official URLs and refresh information are in `references/source-index.md`. Check the official source when current guidance matters or when refreshing the snapshots.

## 2. Baseline and personal overrides

Use the applicable WordPress Coding Standards as a strict baseline for accessibility, documentation, PHP, JavaScript, CSS, HTML, spacing, indentation, and visual formatting. These are not suggestions. Apply Aubrey's personal overrides only where they are explicitly listed below:

- Do not wrap code, comments, or DocBlock text solely to meet an 80-column limit. Treat line width as a readability guideline, not a target or a hard maximum; keep a line intact when that reads more clearly, and wrap where syntax, structure, or readability calls for it. This overrides WordPress guidance and formatter `printWidth` preferences such as Prettier's unless project instructions explicitly require the formatter's output as an enforced step.
- Follow WordPress accessibility guidance completely.
- Use tabs for indentation. Use spaces only when a syntax or data format requires them.
- For JSON, use spaces for indentation and remember that JSON does not support JavaScript trailing commas.
- Do not use XHTML-style self-closing syntax in HTML. Use `<img>` rather than `<img />`.
- For multiline HTML opening tags, put the closing `>` immediately after the final attribute on that same line. Do not put the closing `>` on its own line.
- For multiline HTML opening tags, indent the contents one additional tab beyond the attributes by default. Attributes are indented relative to the opening tag; nested text and elements are indented relative to the closed tag, so they do not strictly align with the attributes. Follow an explicit project convention when one exists.
- When PHP controls an HTML region, prefer PHP alternative syntax and indent the controlled HTML in context:

  ```php
  <?php if ( $visible ) : ?>
  	<p>Visible</p>
  <?php endif; ?>
  ```

- In PHP, do not add indentation inside every PHP tag automatically. Indent according to the surrounding template and context.
- When a standalone `<?php` opening tag is followed by a DocBlock or statement, leave one blank line after the tag. Keep a DocBlock directly adjacent to the declaration it documents; the blank line belongs between `<?php` and the DocBlock, not between the DocBlock and the declaration. This does not apply to inline alternative syntax such as `<?php if ( $visible ) : ?>`.
- In PHP return type declarations, put a space before the colon: `function example( string $value ) : string`. This is Aubrey's spacing override to the WordPress PHP baseline. Do not apply it to PHP alternative-syntax control statements such as `<?php if ( $visible ) : ?>`.
- In PHP documentation, add `@return` only when the function actually returns a value.
- Follow the **Breathing Room Principle** for function-like code: add a blank line after a named function or method opening brace when its body contains multiple logical statements or sections, or when the body contains a complex or multiline statement. If the entire body is one simple statement that fits on one source line, put that statement immediately after the opening brace with no blank line; adding breathing room there invents a separation that the code does not have. Apply the same spacing to an anonymous function, callback, or closure: a one-statement callback is compact when its statement is simple and single-line, but retains the blank line when its body is complex or multiline.
- Follow the **Return Early and Often** principle: exit a function as soon as an invalid, missing, already-completed, or otherwise terminal condition means the remaining work is unnecessary. Keep the normal path flat and visible. Use a bare `return;` when no value is returned. Guard clauses are one technique within this principle, not the name of the principle itself.
- Do not blindly trust runtime parameters in a dynamically typed language. When the expected type cannot be enforced by the language, use one practical guard that tests the parameter's expected type, then return early when it fails. Do not exhaustively test every property or API method when the type test is sufficient. In JavaScript, preserve the expected JSDoc type and use the native type test—for example, `@param {HTMLElement} panel` with `if ( false === panel instanceof HTMLElement ) { return; }`; do not weaken the parameter to `unknown` merely because a guard is present.
- When reading an optional or untrusted PHP array key, use null coalescing before comparing it. Choose the missing-value default according to the intended semantics: use `( $array['key'] ?? false )` when missing should behave as false or should fail a strict string comparison, and use `( $array['key'] ?? '' )` when missing should behave as an empty string. Parenthesize the coalesced expression because `??` has low precedence.
- CSS underscores are allowed.
- Use BEM for CSS component classes: blocks stand alone, elements use `__`, and modifiers use `--`. Refer to the official [BEM overview](https://getbem.com/) and [BEM naming guidance](https://getbem.com/naming/) when the project does not define a stronger local convention.
- Choose CSS class casing from the project's primary language and component ownership. In JavaScript-primary projects, use lower camelCase for CSS-only component names, not snake_case, such as `.bookingButton`. When a selector maps directly to a JavaScript class, preserve that class's casing, such as `.BookingButton`, `.BookingButton__icon`, and `.BookingButton--gold`. In non-JavaScript-primary projects, use conventional lowercase kebab-case BEM such as `.booking-button`, `.booking-button__icon`, and `.booking-button--gold`.
- Keep BEM modifiers as additional classes on the block or element they modify, and keep CSS custom properties under the project's existing token convention, such as `--color-gold` and `--space-s`.
- Prefer class selectors for independently identifiable component and element styling. Add a class when the markup is controlled and the element has its own component identity. Direct tag selectors are appropriate for intentional global defaults, resets, browser normalization, third-party markup, generated content, or other markup that cannot or should not receive independent classes. Scope non-global tag selectors beneath the meaningful class that gives them identity and purpose, and place a concise explanation inside that scope.
- CSS property order is functional first, alphabetical second. Group related properties such as layout, flex, typography, colors, spacing, and positioning; alphabetize only within each group. Do not alphabetize across functional groups.
- CSS colors may use any clear supported notation; do not change color notation without a reason.
- In CSS only, omit optional whitespace immediately inside function parentheses and media-query or other at-rule condition parentheses. Put the opening condition parenthesis directly after its at-rule keyword. Write `var(--color-olive)`, `max(45%, 600px)`, and `@media(max-width: 619px)`, not `var( --color-olive )`, `max( 45%, 600px )`, or `@media ( max-width: 619px )`. Preserve whitespace required for valid syntax or meaning, including the space after a property colon, spaces between comma-separated values, spaces around arithmetic operators such as the `-` in `calc(100% - 2rem)`, media-query separators, and selector combinators. This overrides the WordPress CSS spacing baseline and the general function-call spacing rule; PHP, JavaScript, and other languages retain their strict spacing rules. Indentation, breathing room, property grouping, nesting, and comment placement retain their existing rules.
- Follow **Easy To Manage CSS Organization** when the project supports native CSS nesting. Put one conceptual component under its root selector, with the root's declarations first, ordinary component selectors next, same-element variations after the base component rules, and component-owned responsive sections last. When nesting is unavailable, preserve the same order with equivalent fully qualified selectors.
- Treat CSS nesting depth as a user-controlled style choice. Follow an explicit user preference or project convention even when it differs from this default. Do not rewrite nesting merely to enforce a personal preference when the task does not request organizational cleanup.
- When no stronger preference exists, follow **Identity-Based Nesting** for new CSS and standards-directed cleanup. Keep an independently named class selector flat under the component root because its class already identifies its purpose. Nest a selector when its identity, purpose, or safe scope depends on a meaningful parent class. Unclassed tags in rendered Markdown, CMS output, third-party markup, or supplied content are the primary case: nest them beneath the class responsible for styling that content instead of repeating the parent selector on every rule.
- Pseudo-classes, pseudo-elements, attribute states, combinators, and variation-owned descendants may also use Identity-Based Nesting when they require the parent selector to identify their target. Use `>` only when the direct-child relationship is semantically required; nesting alone does not imply direct ancestry.
- Do not nest one independently named class beneath another merely because the corresponding elements are nested in the current HTML. Do not nest a component under generic ancestors such as `body`, `main`, `.page`, or `.content`; organize around a stable component that can move without taking its styles apart. This is the default organization, not a prohibition against nesting explicitly chosen by the user.
- Identify a same-element variation structurally by an `&.` compound selector, such as `&.card--featured` or `&.card--expanded`. The additional class's spelling does not determine whether an existing selector functions as a variation, but newly authored variation classes must follow the applicable naming standard; use BEM in canonical and generic code. Nest the descendants whose styles are extended by that variation inside the `&.` block so the complete variation is readable in one place.
- Do not flatten variation-owned descendants into repeated selectors such as `&.card--featured .card__title`. Do not move ordinary base descendants into a variation merely because they appear inside the same markup.
- Put component-owned media queries together at the bottom of the component root. Inside each media query, show every root, element, state, and variation change for that responsive condition together instead of scattering media queries through individual selectors. Nest responsive variation descendants inside their applicable `&.` block.
- Order width-based media queries consistently according to the project's responsive direction. In a desktop-first or `max-width` stylesheet, order them from the widest boundary to the narrowest. In a mobile-first or `min-width` stylesheet, order them from the narrowest boundary to the widest. Treat named custom-media aliases, raw width queries, and bounded ranges according to their effective ranges, and do not reorder overlapping conditions when doing so changes the cascade.
- Omit empty media-query blocks. Preserve bounded and one-off conditions when they express real component behavior; do not invent named aliases or force a project's breakpoints into another project's scheme.
- Verify that the project target and tooling support the CSS nesting syntax before using it. If they do not, use equivalent selectors while preserving component-first ordering. When using native nesting, do not rely on selector-name concatenation for modifiers or elements; use explicit selectors such as `&.Button--gold` and `.Button__icon` instead.
- Before deleting CSS during cleanup, inspect the component markup, base styles, related component styles, active states, and variations. Remove a declaration only when it is proven unmatched, ineffective, duplicated by the current cascade, inherited unchanged, or equivalent to an existing default. Do not remove an intentional variation merely because its current call site was not found unless removing retained scaffolding is part of the request.
- For CSS comments that describe a selector's declarations or an at-rule's child blocks, put the comment inside the containing block, after its opening brace and immediately before the code it explains. Keep the surrounding breathing room. Do not put a block comment above the selector when it describes the declarations inside it.
- For a trivial CSS block with one declaration, keep the block compact and put a concise explanation at the end of that declaration line when a comment is useful: `margin: 0; /* Remove the browser margin. */`. Do not spend extra vertical space on a standalone comment for a one-property block.
- Add a blank line after a CSS opening brace when the block has meaningful property groups. Keep a trivial one-property block compact:

  ```css
  .notice-panel {

	position: absolute;
	z-index: 1;

	background-color: #ffffff;
	color: #777777;

	padding: 0.625rem;
  }

  .status-badge {
	background-color: #ffffff;
  }
  ```

- Give a parent block breathing room when it contains multiple logical child blocks: leave a blank line after the opening brace or opening HTML tag before the first child and between sibling blocks. Do not add a trailing blank line immediately before the closing curly brace; close the block directly after its final child or statement. Apply this to CSS at-rules, PHP blocks, JavaScript blocks, and HTML elements when they contain multiple sections. HTML follows the opening and sibling-spacing rule, but has no curly-brace closing rule. Compact simple HTML lists are an exception: when each `li` contains short, simple content, keep each item on one line, keep sibling items adjacent, and do not add blank lines inside the `ul` or `ol`. Expand a list item only when its contents are complex or contain multiple meaningful child elements.
- Treat an HTML comment as its own logical child block. When a comment is inside an HTML parent or a PHP-controlled HTML region, leave a blank line after the parent opening tag before the comment and another blank line between the comment and the child it explains. Do not attach the comment directly to either boundary. A comment at the document or fragment root has no containing parent and does not need invented surrounding markup.

  ```css
  .orbit-card {

	@media(forced-colors: active) {

		background-color: Canvas;
		color: CanvasText;

		border-color: CanvasText;

		.orbit-card__pulse {

			background-color: CanvasText;
			box-shadow: none;
		}
	}
  }
  ```

- Small JavaScript objects and arrays may stay compact. Once they are large enough to benefit from reordering or scanning, put each item on its own line and use a trailing comma when the syntax and target version support it.
- Preserve intentional object and array order. Do not alphabetize them automatically.
- Do not vertically align associative-array arrows or similar key/value separators. Use one space on each side of `=>`; alignment creates a maintenance burden when a key changes length.
- Declare variables separately. Do not use comma-separated variable declarations.
- Wrap new classic browser-loaded JavaScript files (loaded directly via `<script>`) and inline `<script>` blocks in an IIFE by default so functions and declarations do not leak onto `window`. Use the classic WordPress function form `( function () { ... } )();` (passing arguments such as `( function ( $ ) { ... } )( jQuery );` when needed), indented by one tab with normal Breathing Room (a blank line after `{` for multi-statement or multiline bodies and no trailing blank line before `}`). Do not add `'use strict';` unless the project requires it. When code is intentionally global, keep the IIFE wrapper so internal helpers remain private and attach the global explicitly to `window` (for example, `window.closePanel = closePanel;`). Exempt ES modules (`<script type="module">` or files using `import`/`export`) and bundled or Node modules because they are already module-scoped. Do not silently wrap an existing unwrapped browser `.js` file during unrelated edits unless requested or verified safe, because other scripts may rely on its existing globals.
- Avoid string concatenation in every supported language. Prefer the language's native interpolation, templating, formatting, or parameterized-string mechanism instead of assembling a string with `+`, `.`, or an equivalent concatenation operator. In JavaScript, use template literals; in PHP, use interpolation or the applicable formatting mechanism. Use concatenation only when the language or target version provides no viable alternative, and state that constraint.
- Prefer JavaScript template literals for strings by default. This avoids deciding between quote types and avoids unnecessary escaping.
- Format a simple ternary without unnecessary parentheses. Use parentheses when combining multiple tests. For long ternaries, put the question mark and colon on continuation lines:

  ```js
	const result = condition
	? valueWhenTrue
	: valueWhenFalse;
  ```

- In languages with ternary expressions, when a simple conditional only chooses a value to assign—especially when it initializes a missing value—use a ternary instead of an `if` block. Assign the ternary result once. Use `if` for multiple branches, multiple statements, side effects, or early returns:

  ```js
	groupedTasks[ day ] = undefined === groupedTasks[ day ]
		? []
		: groupedTasks[ day ];
  ```

- When testing a known boolean, compare explicitly with `false === value` instead of using bang negation such as `! value`. For nullable or missing values, use the known value such as `null === value` or `undefined === value`; do not change the data test's meaning merely to avoid `!`.
- Do not add parentheses around a simple type or boolean test when the language's operator precedence already makes the comparison unambiguous. For example, write `false === panel instanceof HTMLElement`, not `false === ( panel instanceof HTMLElement )`.

- Keep one- and two-parameter function calls inline when they remain readable. For calls with more than two parameters, put one parameter on each line and add a trailing comma only when the target language and version support trailing commas in function calls.
- Outside CSS, apply WordPress function-call spacing exactly: no space between a function or method name and its opening parenthesis, and one space inside the opening and closing parentheses. Use `fetch( requestUrl, { ... } );`, not `fetch(requestUrl, { ... });` and not `fetch ( requestUrl, { ... } );`.
- For multiline calls, put a space between the final argument expression and the closing parenthesis. An object argument therefore closes as `} );`, never `});`.
- Apply the same spacing to nested calls, constructors, methods, and calls with one or two parameters: `getDisplayName( user )`, `new FormData( form )`, and `replaceCardContent( card.element, data.content )`.
- Strongly encourage useful comments in CSS, HTML, PHP, JavaScript, and other supported languages. Use a concise comment to explain non-obvious rationale, construction, constraints, accessibility behavior, state changes, intentional ordering, or why work is performed once. Comments are an intentional reading layer, but do not add one merely because comments are encouraged.
- Prefer one-line comments. Do not stack several `//` lines to explain one idea. If an explanation truly needs multiple lines, use a block comment with `/*` and `*` lines, never a DocBlock opener `/**` for an inline code comment. Reserve `/**` for documentation attached to a declaration.
- Do not add comments that merely restate a function name, DocBlock, selector, property assignment, obvious call, or straightforward control flow. Do not use code comments to teach or justify a coding principle such as DRY, Inline Temp, ternary selection, or breathing room. The code should demonstrate the principle; the comment should describe domain behavior, non-obvious intent, a constraint, an edge case, accessibility or state behavior, or a meaningful structure. Do not hyper-document ordinary function calls. Summarize a call's purpose only when its role in the current function is not obvious, and keep the comment immediately before the code it describes. Keep comments accurate when the code changes.
- Keep comments before the code they describe and precede inline comments with a blank line, as required by the WordPress JavaScript standard.

## 3. Avoid meaningless variables

Do not create a local variable merely for convenience, to rename a directly available value, or to relay a value into a function. This is the refactoring commonly called **Inline Temp**, and the style rule is **Don't Use Variables Un-necessarily**.

Prefer direct access:

```js
replaceCardContent( card.element, data.content );
```

Avoid convenience aliases:

```js
const cardElement = card.element;
const content = data.content;

replaceCardContent( cardElement, content );
```

This applies to literals, properties, function arguments, return values, constructed values, and nested expressions—not only to object properties.

Create a variable when it provides real value, such as when it:

- prevents an expensive, fetched, side-effectful, or otherwise non-repeatable operation from happening repeatedly;
- is used in multiple places;
- captures a required snapshot;
- represents required state that cannot be safely or clearly inlined; or
- is required by the language or API.

Being computed is not, by itself, a reason to create a variable. A simple pure expression that is used once is still an unnecessary Inline Temp. Do not keep a one-use variable merely because the expression is arithmetic, a ternary, a property path, a string interpolation, or a constructed value. Inline it where it is used:

Bad:

```js
const horizon = now + 15 * 60 * 1000;

return signals.filter( function ( signal ) {
	return signal.startsAt <= horizon;
} );
```

Good:

```js
return signals.filter( function ( signal ) {
	return signal.startsAt <= now + 15 * 60 * 1000;
} );
```

The same rule applies to a pure one-use transformation such as `visibleSignals`. Do not split a filter-and-map pipeline into a named intermediate value unless the separate binding is required for a snapshot, repeated use, or correctness.

Do not create a variable solely because a literal is repeated. Repeating a simple literal can be clearer and easier to edit than introducing a shared alias:

```js
const locations = {
	primary: {
		city: `Albuquerque`,
		state: `New Mexico`,
	},
	secondary: {
		city: `Albuquerque`,
		state: `New Mexico`,
	},
};
```

Reuse a computed result:

```js
/**
 * Renders a user.
 *
 * @since Unknown
 *
 * @param {object} user User data.
 * @return {object} Rendered user data.
 */
function renderUser( user ) {

	const displayName = getDisplayName( user );

	return {
		name: displayName,
		label: `User: ${displayName}`,
		ariaLabel: displayName,
	};
}
```

If direct code needs explanation, prefer a focused comment above the direct expression over a meaningless alias.

### Document practical data types

When maintaining existing documentation or creating explicitly requested documentation, identify the actual broad runtime type and explain the expected contents in plain language. Use simple types such as `array`, `object`, `string`, `int`, `bool`, `HTMLElement`, or `Promise` when appropriate. Do not encode a complete nested array or object schema in every DocBlock; that creates a needless maintenance burden and falsely presents internal structure as a universal contract.

Inspect the source of the data before writing the DocBlock so the broad type and purpose are accurate. A function that uses `.map()` returns an array, an object literal returns an object, and a fetch chain returns a Promise. The implementation and the broad documentation must agree.

Use a project-established named type only when the project already requires it as a public or shared contract. Do not invent inline object-property shapes, array-element shapes, or standalone typedefs merely to enumerate internal fields in a single function or example. Explain those contents in the parameter or return description instead.

This is separate from runtime guarding. Documentation may say `@param {array} tasks Task records.` without claiming a complete schema; the implementation may still validate or use the fields it needs.

## 4. Compliance gate

Before presenting code as compliant, verify all of the following:

Review the exact final code that will be shown, not the intended design or an earlier draft. Treat examples in chat, diffs, plans, and explanations as production code for this gate. Inspect every local variable's use count, every function's documentation, every documented data shape, and every parent-child block boundary before output.

- Project-local instructions and enforced formatter, linter, compiler, type-checker, and runtime rules were inspected.
- The applicable WordPress language references were read, along with documentation references when existing blocks were maintained or new blocks were explicitly requested.
- The target language/runtime version is known, or the assumption is stated before version-dependent syntax is used; never silently assume support.
- No new DocBlock, JSDoc, or equivalent declaration documentation block was created without an explicit user request. No preference question was asked. Missing blocks and documentation tags on undocumented declarations are acceptable. Any conflicting project requirement was resolved before creating new blocks.
- Existing documentation blocks were preserved and updated to reflect changes to their code. Existing and explicitly requested function or method blocks directly precede their declarations unless an explicit project standard says otherwise.
- For existing or explicitly requested function documentation, follow the applicable WordPress summary, parameter, return, and version-tag rules, including `@since`. For new code with explicitly requested documentation, use the current date in `Month D, YYYY` format, such as `@since July 18, 2026`. Never replace an existing `@since`; when modifying documented code, add another `@since` line with the current date and a concise description of the change. Use `@since Unknown` only when the original introduction date cannot be established. Do not create a block solely to add a tag.
- When maintaining existing blocks or creating explicitly requested ones, determine human authorship once when first needed in a project by inspecting project metadata, available history, or asking the user. Do not add `@author` when the project is clearly authored by one person. When a project clearly has multiple human authors and the function's author is known, add `@author Name <email>` in that exact format. For Aubrey's documented identity, the exact tag is `@author Aubrey Portwood <aubreypwd@icloud.com>`, but never copy that identity into an unrelated project. If authorship is unclear, omit `@author`. Never identify Codex, Claude, an AI agent, or a model as the author.
- Where documentation exists or was explicitly requested, it uses a simple accurate runtime type and a plain-language description of its contents. Reject unnecessarily verbose nested array/object schemas and invented typedefs when a broad type is sufficient. Verify that array-versus-object documentation matches the actual return expression.
- `@return` appears only when the function actually returns a value. Do not add `@return void` unless the applicable project standard explicitly requires it.
- A standalone `<?php` tag has a blank line before a following DocBlock or statement, while the DocBlock remains directly adjacent to its declaration.
- Parent blocks and HTML elements with multiple logical child blocks have a blank line after their opening syntax and between sibling blocks. Curly-braced languages have no trailing blank line immediately before the closing brace; HTML has no corresponding trailing-curly rule.
- HTML comments count as logical child blocks and have breathing room from both the parent opening tag and the child they explain.
- The Breathing Room Principle was applied to named functions and methods with multiple logical statements or sections, and to functions whose body is complex or multiline. Trivial one-statement bodies whose statement fits on one source line remain compact; nested callbacks and closures follow the same distinction, with breathing room after their opening brace only when their bodies contain multiple logical sections or complex or multiline statements.
- Simple HTML lists remain compact: keep short `li` items on one line and adjacent to one another without blank lines inside the list. Do not apply the general parent-spacing rule mechanically to a short list.
- CSS, PHP, and JavaScript blocks have no trailing blank line immediately before a closing curly brace. HTML is not subject to this curly-brace rule.
- PHP return type declarations have a space before the colon. Do not confuse this with the colon in PHP alternative syntax.
- CSS functions and media-query or other at-rule conditions omit optional whitespace immediately inside parentheses, and the at-rule keyword touches its opening condition parenthesis. Reject padded forms such as `var( --color-olive )` and `@media ( max-width: 619px )`. Preserve spaces required for syntax or meaning, including property-colon spacing, comma-separated values, arithmetic operators, and media-query separators. This rule applies only to CSS; PHP, JavaScript, and other languages retain their strict spacing rules. Project tooling, indentation, breathing room, grouping, nesting, and comment rules still apply.
- CSS comments describing declarations or child blocks are inside the containing selector or at-rule, not above it.
- One-property CSS blocks use an end-of-line comment when a comment is useful; multi-property groups use a separate comment inside the block.
- Easy To Manage CSS Organization is followed: the root owns its base rules, same-element `&.` variations own their extended descendants, and responsive sections appear together at the bottom of the component.
- The user's explicit CSS nesting preference and the project's established convention were honored. In their absence, Identity-Based Nesting was applied: independently named class selectors remain flat by default, while selectors that depend on a meaningful parent for identity or safe scope are nested beneath it.
- CSS class casing follows the project-aware BEM rule: verify whether the project is JavaScript-primary, whether the class maps to a JavaScript class, and whether the `__` and `--` delimiters are preserved before approving a selector.
- CSS component and element rules use classes when they have independent identities. Non-global tag selectors are limited to intentional generated, supplied, third-party, or otherwise unclassed content; they are nested beneath the meaningful class that supplies their scope and include an accurate rationale inside that scope.
- Native CSS nesting does not concatenate modifier or element names; reject selector-name concatenation when native CSS nesting is in use, and require explicit compound or descendant selectors instead.
- Absent an explicit user or project preference, CSS nesting and indentation do not mirror DOM or wrapper depth. Independently named base descendants are not buried inside other class selectors, while parent-dependent selectors use meaningful scope nesting.
- Same-element variations are recognized by their structural `&.` selector rather than by naming conventions. Variation-owned descendants are nested inside the variation block, including inside responsive sections; ordinary base descendants remain outside it.
- Component-owned media queries are grouped at the bottom of the root, contain all affected component levels for that condition, and contain no empty placeholders.
- Width-based responsive conditions follow the project's direction and effective ranges: widest-to-narrowest for desktop-first or `max-width`, narrowest-to-widest for mobile-first or `min-width`, with cascade-sensitive overlaps preserved.
- Cleanup removed only declarations proven unnecessary after inspecting markup, base styles, related styles, states, and variations. Intentional variation scaffolding was not deleted merely because no current call site was found.
- JavaScript and PHP function-call spacing follows the exact WordPress form, including spaces inside parentheses and `} );` for multiline calls.
- One- and two-parameter calls are not split unnecessarily; larger calls use one parameter per line.
- Trailing commas in function argument lists are present only when target-language and target-version support is confirmed.
- Tabs, semicolons, whitespace, braces, comments, and blank lines follow the applicable WordPress rules, subject to the CSS optional-horizontal-whitespace override above. For discretionary line wrapping, follow the readability-based override above instead of an 80-column target.
- Strings in every supported language use native interpolation, templating, formatting, or parameterization instead of concatenation whenever an alternative exists. JavaScript uses template literals by default, and variables are declared separately.
- New classic browser-loaded JavaScript files and inline `<script>` blocks are wrapped in a classic WordPress function IIFE `( function () { ... } )();` (passing arguments like `jQuery` when needed), indented one tab with normal Breathing Room, and without `'use strict';` unless project-required. Intentional globals are attached explicitly via `window.*` from inside the IIFE. ES modules (`<script type="module">` or `import`/`export`) and bundled or Node modules are exempt. Existing unwrapped browser `.js` files are not silently wrapped during unrelated edits unless requested or verified safe.
- Objects and arrays preserve intentional order and are not alphabetized without instruction.
- Associative-array arrows are not vertically aligned; use one space on each side of `=>` so changing one key does not require reformatting sibling entries.
- No meaningless single-use variables or convenience aliases were introduced. A pure one-use computation is rejected even when it has a descriptive name or is assigned to a variable for readability.
- Repeated computation, fetching, side effects, and transformations are not repeated unnecessarily.
- Simple literal repetition has not been turned into a needless alias or abstraction.
- Ternaries are kept compact when simple and broken at `?` and `:` only when long or complex.
- A simple conditional assignment uses a ternary and assigns the result once; `if` is reserved for multiple branches, multiple statements, side effects, or early returns.
- Known boolean false checks use explicit comparisons such as `false === value`, not bang negation. Nullable and missing-value checks use their actual known values.
- Simple boolean and type-test expressions do not have unnecessary grouping parentheses when operator precedence already makes their evaluation order clear.
- Runtime parameters in dynamically typed code have one practical expected-type guard before use when static typing cannot enforce the contract. Reject exhaustive defensive checks when that guard is sufficient, and keep the documented parameter type specific.
- Return Early and Often was applied: terminal conditions exit before later work, and the normal path is not unnecessarily nested inside conditionals.
- Optional PHP array keys are protected with `??` before comparison, with a deliberate default matching the intended missing-value semantics and explicit parentheses around the coalesced expression.
- Accessibility behavior is complete and accurate before it is described as accessibility-compliant.
- Every example included in the answer follows all unrelated standards too; an example must not teach one rule while violating another.
- Helpful comments are present where they explain construction, purpose, context, or state; comments are concise and maintained with the code.
- Redundant comments that merely restate declarations, DocBlocks, or obvious code were removed.
- Comments do not explain coding principles or justify obvious assignments; they convey reader-facing domain intent or non-obvious behavior.
- Multi-line code commentary uses `/* ... */`, not a `/** ... */` DocBlock, unless it documents a declaration.

Run available project validation tools after this static review. If no tooling is available, perform the review manually and disclose that limitation.

## 5. Compatibility and correctness

Before using syntax whose support varies, determine the target language and version from project configuration or explicit user information. Do not add trailing commas to function calls unless support is confirmed. The same compatibility check applies to template literals, language features, and formatting accepted by the project toolchain.

If no target version can be established, ask for it or state a deliberate compatibility assumption before generating code. Do not silently use `export`, `const`, arrow functions, template literals, trailing commas in calls, or other version-dependent syntax.

Do not apply this skill mechanically when a project has stronger local rules. Preserve behavior, intentional ordering, semantic comments, and established framework conventions. Keep changes focused and avoid unrelated cleanup. Do not call code standards-compliant until the compliance gate passes.

## 6. References

Read only the relevant local reference when needed:

- `references/source-index.md` — official sources and snapshot metadata.
- `references/wordpress-coding-standards.md` — general baseline.
- `references/accessibility.md` — accessibility baseline.
- `references/css.md` — CSS baseline.
- `references/html.md` — HTML baseline.
- `references/php.md` — PHP baseline.
- `references/javascript.md` — JavaScript baseline.
- `references/javascript-documentation.md` — JavaScript documentation baseline.
- `references/php-documentation.md` — PHP documentation baseline.
- `references/good-examples.md` — canonical positive examples for CSS, HTML, PHP, JavaScript, and combined templates.
- `references/bad-examples.md` — canonical reject list of known failure patterns.
- `references/examples.md` — earlier conversation-derived examples retained as supporting history.

Read `references/good-examples.md` before generating code and compare the final output with `references/bad-examples.md` before presenting it. Use `references/examples.md` only as supporting history when a decision is not covered by the canonical files.

Any example explicitly labeled `Bad` is a recognition fixture only. Never copy it into code presented as compliant.
