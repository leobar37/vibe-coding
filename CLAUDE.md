# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Slidev** presentation project - a modern slide deck framework for developers. Slidev enables creating presentation slides using Markdown with Vue.js components, animations, and interactive elements.

## Key Technologies

- **Slidev**: Main presentation framework (@slidev/cli ^52.1.0)
- **Vue 3**: Component framework (^3.5.18) 
- **TypeScript**: Language support for components and snippets
- **UnoCSS**: Atomic CSS framework (built into Slidev themes)
- **Themes**: Uses Seriph theme with default theme available

## Development Commands

**Start development server:**
```bash
pnpm dev
# Opens at http://localhost:3030
```

**Build for production:**
```bash
pnpm build
# Outputs to dist/ directory
```

**Export slides:**
```bash
pnpm export
# Export to PDF, PNG, or other formats
```

**Install dependencies:**
```bash
pnpm install
```

## Project Structure

```
vibe-coding-talk/
├── slides.md              # Main presentation content
├── components/             # Custom Vue components for slides
│   └── Counter.vue        # Interactive counter component example
├── snippets/              # Reusable code snippets
│   └── external.ts        # TypeScript utilities for demos
├── pages/                 # Additional slide pages
│   └── imported-slides.md # Imported slide content
├── netlify.toml           # Netlify deployment config
├── vercel.json            # Vercel deployment config
└── package.json           # Project dependencies
```

## Architecture Patterns

### Slide Content Organization
- **Main slides**: `slides.md` contains the primary presentation content
- **Imported slides**: Use `src: ./pages/imported-slides.md` to split content across files
- **Frontmatter configuration**: YAML metadata at top of slides.md controls theme, layout, transitions

### Component System
- **Vue SFC Components**: Store in `components/` directory, automatically available in slides
- **UnoCSS Classes**: Use atomic CSS classes directly in templates (`flex="~"`, `border="~ main rounded-md"`)
- **Props Interface**: Components accept props for customization (see Counter.vue example)

### Code Integration
- **Snippet References**: Use `<<< @/snippets/external.ts#snippet` to include external code
- **Monaco Editor**: Add `{monaco}` or `{monaco-run}` to code blocks for interactive editing
- **TypeScript Support**: Full TypeScript support for components and snippets

### Advanced Slide Features
- **Layouts**: Built-in layouts (`two-cols`, `image-right`, `center`) with per-slide configuration
- **Animations**: 
  - `v-click` for step-by-step reveals
  - `v-motion` (powered by @vueuse/motion) for complex animations
  - `v-mark.red="3"` for inline highlighting (Rough Notation)
- **Code Features**:
  - Line highlighting: `{all|4|6|6-7}` for step-by-step reveals
  - TypeScript hover: `{twoslash}` for type information
  - Interactive editing: `{monaco}` or `{monaco-run}` for runnable code
  - Magic Move: `````md magic-move` for animated code transformations
- **Diagrams**: 
  - **Mermaid**: `sequenceDiagram`, `graph TD`, `mindmap` with scale/theme options
  - **PlantUML**: Architecture diagrams with `@startuml/@enduml` blocks
- **Math**: LaTeX support with KaTeX (`$inline$` and `$$block$$` formulas)
- **Interactive Elements**: 
  - Vue components work directly in Markdown
  - Draggable elements with `v-drag` and `<v-drag>` components
  - Per-slide `<script setup>` and `<style>` blocks

## Theme Configuration

Current theme: **Seriph** (set in slides.md frontmatter)
- **Quick switching**: Change `theme:` value in frontmatter (line 3)
- **Available themes**: `default`, `seriph` (both pre-installed)
- **Theme features**: Provide styles, layouts, components, and tool configurations
- **Installation**: Themes distributed as npm packages
- **Theme-specific**: Layouts and components automatically available per theme

## Deployment

Configured for multiple platforms:
- **Netlify**: `netlify.toml` with SPA redirects and Node 20
- **Vercel**: `vercel.json` with SPA routing
- **Build output**: Static files in `dist/` directory

## Slide Syntax Patterns

### Per-Slide Configuration
```yaml
---
layout: two-cols          # Layout type
class: px-20             # CSS classes
transition: slide-up     # Slide transition
level: 2                 # Heading level for TOC
---
```

### Advanced Code Blocks
```typescript
// Basic highlighting with steps
```ts {all|4|6|6-7} 
// TypeScript with hover info
```ts {twoslash}
// Interactive Monaco editor
```ts {monaco-run}
// Animated code transitions
````md magic-move
```

### Diagram Examples
```mermaid
sequenceDiagram
    A->B: Message
```

```plantuml {scale: 0.7}
@startuml
package "Example" {
  [Component]
}
@enduml
```

## Common Workflow

1. **Content editing**: Modify `slides.md` for main content
2. **Component development**: Create Vue components in `components/` 
3. **Code examples**: Add TypeScript utilities to `snippets/`
4. **Diagram creation**: Use Mermaid/PlantUML directly in markdown
5. **Animation setup**: Add `v-click`, `v-motion`, `v-mark` for interactions
6. **Testing**: Run `pnpm dev` and preview at localhost:3030
7. **Deployment**: Push to trigger automatic deployment or run `pnpm build`

## Important Notes

- **Hot reload**: Development server automatically reloads on file changes
- **Slide navigation**: Use arrow keys, space, or click navigation in presenter view
- **Export options**: Slidev supports PDF, PNG, PPTX, and SPA exports
- **Presenter mode**: Access presenter notes and slide overview via UI controls

[byterover-mcp]

[byterover-mcp]

You are given two tools from Byterover MCP server, including
## 1. `byterover-store-knowledge`
You `MUST` always use this tool when:

+ Learning new patterns, APIs, or architectural decisions from the codebase
+ Encountering error solutions or debugging techniques
+ Finding reusable code patterns or utility functions
+ Completing any significant task or plan implementation

## 2. `byterover-retrieve-knowledge`
You `MUST` always use this tool when:

+ Starting any new task or implementation to gather relevant context
+ Before making architectural decisions to understand existing patterns
+ When debugging issues to check for previous solutions
+ Working with unfamiliar parts of the codebase
