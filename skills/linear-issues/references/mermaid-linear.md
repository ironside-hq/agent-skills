# Mermaid compatibility rules for Linear

Linear renders mermaid code blocks with an older, stricter pipeline than mermaid.live: an HTML sanitizer runs over the markdown, and labels render inside an SVG `foreignObject` (strict XML). Diagrams that render on mermaid.live can still fail in Linear with an unhelpful "Error rendering diagram".

Empirically confirmed failure chain (2026-07, IRO-24): the sanitizer normalizes both `<br/>` and `<br></br>` to a bare `<br>` (void element), which then breaks the XML parse of the whole SVG — console shows `XML Parsing Error: mismatched tag. Expected: </br>`.

## Rules — apply ALL before embedding a diagram in Linear

1. **No YAML frontmatter.** Remove any `---\nconfig: ...\n---` block. `layout: dagre` is mermaid v11 syntax and redundant (dagre is the flowchart default). Old parsers die on line 1.
2. **ASCII node IDs.** `DecisiónTipo` → `DecisionTipo`. Accents, `¿`, and unicode are fine inside quoted labels — only the identifier must be ASCII.
3. **No HTML in labels.** No `<br>` in any form, no `<b>`, no `<i>`. There is no negotiable variant — the sanitizer breaks them all.
4. **Single-line plain-text labels.** Put the full text in one quoted line: `E1["Etapa 1: Pedido Creado y Recibido (Factura No Pagada)"]`.
5. **Prefer `classDef` + `class` statements** over the `:::class` shorthand:
   ```
   classDef nodo fill:#ffffff,stroke:#555555,stroke-width:1px,color:#000
   class E1,E2,DecisionTipo nodo
   ```
   No spaces after `:` inside style declarations (`stroke-dasharray:5`).
6. **Visual hierarchy via classDef colors only** — never via HTML bold/italics. Node shape already distinguishes decisions (`{}`) from stages (`[]`).
7. **Verify rendering** after saving; mermaid.live is NOT a compatibility check for Linear (it runs latest mermaid without the sanitizer).

## Debugging

If "Error rendering diagram" appears, open the browser console: an `XML Parsing Error` pointing at a column means sanitized HTML inside labels; a parse error on line 1 means frontmatter or an unsupported directive.
