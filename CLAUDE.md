<!-- GSD:project-start source:PROJECT.md -->
## Project

**TMforum Training Presentation**

A slide-based web presentation (HTML/CSS/JS, no framework) that teaches a backend development team the foundational concepts of TMforum standards. Designed for a 30-45 minute screen-shared session, and later serves as a self-study reference when developers access the repository directly.

**Core Value:** Developers understand *why* TMforum structures things the way it does — not just what the APIs look like, but the conceptual model behind them (Product/Service/Resource, Catalog/Inventory/Order, Parties).

### Constraints

- **Timeline**: 30 minutes to build — keep it simple, no over-engineering
- **Tech stack**: Pure HTML/CSS/JS — no frameworks, no build tools, no dependencies
- **Audience**: Software engineers who know APIs but not TMforum domain concepts
- **Language**: Presentation content in English (team works in technical English)
- **Examples**: Use home internet delivery as the running example throughout all sections
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Recommended Stack
### Core: Single HTML File with Embedded CSS/JS (No Libraries for Slides)
- The project constraint is "30 minutes to build, no over-engineering"
- Slide frameworks (reveal.js at 300KB+, WebSlides) are designed for complex multi-feature presentations and bring configuration overhead that exceeds the actual slide logic needed
- A custom slide engine for this use case is trivial: CSS scroll-snap for the core mechanic, with a thin JS layer for keyboard enhancement and progress tracking
- No build step, no dependency management, no version conflicts -- ever
- The presenter and future readers see exactly how it works
### Slide Navigation: CSS Scroll-Snap + Minimal JS
- Scroll-snap provides built-in smooth transitions (no CSS transition code needed)
- Works with trackpad/mouse scroll natively -- good for self-study mode
- No Mermaid rendering issues (all slides are in the layout flow, just off-viewport)
- Arrow keys map naturally to `scrollBy()` calls
- Progress can be computed from `scrollLeft` position
### Diagram Rendering: Mermaid.js via CDN
| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Mermaid.js | 11.13.0 | Render relationship diagrams (flowcharts, entity relationships) from text definitions | Text-based diagrams live in the HTML source, easy to edit, render as SVG at runtime |
- The presentation needs 3-4 relationship diagrams (Product/Service/Resource layers, Catalog/Inventory/Order flow, Party relationships)
- Mermaid renders flowcharts and entity-relationship diagrams from plain text -- no drawing tools, no image exports to maintain
- Diagrams are version-controlled as text, not binary image files
- Editing a diagram means changing a few lines of text, not recalculating SVG coordinates
- The `neutral` theme works well for professional presentations
- At ~1.5MB loaded, it is the heaviest dependency -- but it replaces hours of manual SVG authoring
- Hand-authored SVG for relationship diagrams (boxes, arrows, labels) easily becomes 50-100 lines of verbose markup per diagram vs 5-10 lines of Mermaid syntax
### Syntax Highlighting: NOT NEEDED
| Decision | Rationale |
|----------|-----------|
| Do NOT include highlight.js | This presentation teaches TMforum domain concepts, not code. If a JSON snippet is shown (e.g., API structure overview), a simple `<pre><code>` with manual CSS styling is sufficient for 2-3 small snippets. Adding highlight.js (70KB+) for cosmetic JSON coloring is over-engineering. |
### CSS for Polished UX
#### Slide Transitions
#### Section Color Theming (visual wayfinding)
#### Progressive Element Reveal (within a slide)
### Typography & Styling: System Font Stack
| Technology | Purpose | Why |
|------------|---------|-----|
| System font stack | Clean, professional typography | No font loading delay, no CDN dependency, looks native on every OS. Works offline. |
### UX Polish Recommendations
| UX Detail | Implementation | Why It Matters |
|-----------|---------------|----------------|
| Progress bar (thin line at top) | CSS `width` updated on scroll event, percentage of total scrollLeft | Audience always knows how far through the deck they are |
| Section indicator | Text overlay showing "Section 3: Product/Service/Resource" | Audience tracks context during a 30-45 min talk |
| Slide counter ("14 / 28") | DOM text updated on scroll | Presenter knows their position without looking at notes |
| Generous whitespace | `padding: 4rem` on slides, `line-height: 1.6` | Screen-shared content needs breathing room; compression artifacts eat fine detail |
| High contrast text | `#1a1a2e` on `#ffffff` (or similar ~19:1 ratio) | Remote viewers on compressed video streams need high contrast |
| Large minimum font size | 24px body, 36px+ headings | Must be legible at screen-share resolution (typically 1080p compressed) |
| Consistent layout grid | CSS Grid or Flexbox centering per slide | Every slide feels like it belongs to the same deck |
## Complete Dependency List
| Dependency | Type | Size | Required? |
|------------|------|------|-----------|
| Mermaid.js 11.13.0 | CDN (ESM module) | ~1.5MB | Yes -- diagrams are core to the presentation |
| Everything else | Vanilla HTML/CSS/JS | 0KB external | N/A |
## Alternatives Considered
| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Slide engine | Custom (scroll-snap + ~60 LOC JS) | reveal.js 5.x | 300KB+ framework for something achievable in 60 lines. Adds configuration complexity, version management, and CDN dependency for no benefit. |
| Slide engine | CSS scroll-snap | CSS class-toggle (display:none) | Scroll-snap gives native smooth transitions, works with trackpad/mouse, and avoids Mermaid rendering issues with hidden elements. Class-toggle requires manual transition CSS and has the display:none SVG problem. |
| Slide engine | CSS scroll-snap | CSS `:target` | Clever but fragile. URL fragment navigation breaks with browser back-button expectations, no keyboard nav without JS anyway, harder to add slide counter. |
| Diagrams | Mermaid.js | Hand-authored inline SVG | 50-100 lines of SVG markup per diagram vs 5-10 lines of Mermaid text. Editing SVG coordinates manually is error-prone and slow. Mermaid handles layout automatically. |
| Diagrams | Mermaid.js | D3.js | Massively over-powered. D3 is for data visualization, not static relationship diagrams. |
| Diagrams | Mermaid.js | Graphviz/viz.js | Less actively maintained, worse browser integration, Mermaid syntax is more readable. |
| Syntax highlighting | None (manual CSS) | highlight.js / Prism.js | No significant code in the presentation. Over-engineering for 2-3 small JSON snippets. |
| Animations | CSS transitions | GSAP / Anime.js | Adding an animation library to a training deck is overkill. CSS handles fade/slide transitions natively. |
| Fonts | System stack | Google Fonts | Network dependency for a filesystem-openable file. Breaks offline use. |
## File Structure
## Browser Compatibility
- CSS scroll-snap -- supported in all modern browsers (Chrome 69+, Edge 79+, Firefox 68+, Safari 11+)
- ES modules (`type="module"`) -- supported in all modern browsers
- CSS custom properties -- supported
- CSS flexbox/grid -- supported
- Mermaid.js 11.x -- requires ES module support (all modern browsers)
## Sources
- [Mermaid.js GitHub Releases](https://github.com/mermaid-js/mermaid/releases) -- v11.13.0 confirmed (March 2025)
- [Mermaid.js Official Docs](https://mermaid.js.org/intro/) -- CDN usage and initialization
- [highlight.js](https://highlightjs.org/) -- v11.11.1 (noted for potential future use)
- [cdnjs Mermaid](https://cdnjs.com/libraries/mermaid) -- CDN availability confirmed
- [HTML Slides Without Frameworks](https://chenhuijing.com/blog/html-slides-without-frameworks/) -- CSS-only approach analysis
- [CSS-Tricks: CSS Scroll Snap Slide Deck](https://css-tricks.com/css-scroll-snap-slide-deck/) -- Scroll-snap technique reference
- [MDN: scroll-snap-type](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-snap-type) -- CSS specification reference
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd:quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd:debug` for investigation and bug fixing
- `/gsd:execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd:profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
