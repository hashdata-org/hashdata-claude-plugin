# FormDraft format

`create_form` (`source: { "type": "draft", "draft": ... }`) and `add_elements` (`draft`) take this object. Get each question type's `config` schema and rule operators from `describe_question_types`.

```
FormDraft  { pages: Page[] }                                    1-50 pages
Page       { key?, elements: Element[], navigation? }
Element    one of:
  question { kind: "question", key?, type, title, description?, required?,
             comments?, photos?, actionPlan?, fieldName?, variableName?, config?,
             visibleWhen? | hiddenWhen? }
  section  { kind: "section", key?, title, description?, style?, visibleWhen? | hiddenWhen? }
  text     { kind: "text", key?, title?, text? | html?, visibleWhen? | hiddenWhen? }
Condition  { match?: "ALL" | "ANY" | "NONE", rules: Rule[] }            ALL by default
Rule       { question, operator, value? | optionKey? }
navigation { branches: [{ when: Condition, goTo }] }                    first branch that holds wins
goTo       "NEXT" | "END" | { page: pageKey } | { element: elementKey }
```

- **Keys** are temporary names: a letter, then up to 39 letters, digits, `_` or `-`. They must not look like a 24-character hex id. Give a key to every page, question and option that a rule, navigation or default refers to.
- **Rules** can only test questions placed before the element, or before the end of the page for navigation. `operator` must be one the question type accepts. `value` is required except for FILLED, EMPTY and DISPLAYED. Select questions use `optionKey` instead of `value`. In `add_elements`, `question` and `optionKey` may also be ids of the existing form from `get_form`.
- **Options** of select questions go in `config.options`: `{ key?, text, label?, value? }`. `value` is a numeric score; give it to every option or to none.
- **Add-ons**: `comments` and `actionPlan` take `"OFF"`, `"OPTIONAL"`, `"REQUIRED"` or `{ mode, onlyWhenOptions }`. `photos` takes `"OFF"`, `"ON"` or `{ minPhotos, maxPhotos, allowGallery, onlyWhenOptions }`. `onlyWhenOptions` lists option texts, labels or keys of the same question.
- **Section style** (optional): `{ fontFamily?, fontSize?, fontWeight?, color?, backgroundColor?, alignment?, borderWidth?, borderStyle?, borderColor?, borderSides?, borderRadius?, margin?, padding? }`. Colors are `#RRGGBB`; sizes are px (font 10-48, border 0-10, radius 0-50, each side of `margin`/`padding` 0-100); `fontFamily` is one of ARIAL, VERDANA, TAHOMA, TREBUCHET, GEORGIA, TIMES, COURIER; `fontWeight` 400, 500, 600 or 700; `alignment` start, center or end; `borderSides` ALL, BOTTOM, TOP or LEFT. A section without `style` copies the style of the previous section; `style: {}` keeps the theme default. `update_element` changes it with `changes.style` (`null` or `{}` restores the theme default). Hiding a section with a rule hides only its header, not the questions after it.
- **Text blocks**: `title` is an internal name shown in the form builder and in `get_form`, never to respondents; give every text block a short one (up to 100 characters). The content goes in exactly one of `text` (plain text, shown in heading size; blank lines separate paragraphs) or `html` (simple HTML: `p`, `br`, `strong`, `em`, `u`, `s`, `sub`, `sup`, `h1`-`h6`, `blockquote`, `ul`, `ol`, `li` and `a` with an `http`, `https` or `mailto` href; lists nest up to 8 levels). Anything else in `html` (classes, styles, images, tables, scripts) is refused, not removed. For body paragraphs use `html` with `<p>`; for a heading respondents see, use `<h2>` or `<h3>` in `html`. `update_element` renames a text block with `changes.title` (`""` removes it) and replaces its whole content with `changes.text` or `changes.html`.
- **Formulas**: a FORMULA question reads earlier numeric questions through their `variableName`; its `config.formula` is required.

Example: one page, with a photo and an action plan required only on "Non-compliant", and a comment shown after it.

```json
{
  "pages": [{
    "elements": [
      { "kind": "section", "title": "Storage" },
      {
        "kind": "question", "key": "fridge", "type": "SELECT_ONE_RADIO", "required": true,
        "title": "Fridge temperature within range?",
        "config": { "options": [
          { "key": "ok", "text": "Compliant" },
          { "key": "nok", "text": "Non-compliant" },
          { "text": "N/A" }
        ] },
        "photos": { "minPhotos": 1, "onlyWhenOptions": ["nok"] },
        "actionPlan": { "mode": "REQUIRED", "onlyWhenOptions": ["nok"] }
      },
      {
        "kind": "question", "type": "TEXT_MULTI_LINE", "title": "What did you observe?",
        "visibleWhen": { "rules": [{ "question": "fridge", "operator": "EQUAL", "optionKey": "nok" }] }
      }
    ]
  }]
}
```
