# Typography

## Typeface

**Rethink Sans** (Google Fonts)  
Weights: 400, 500, 600, 700

## Type Scale

### Headings

| Level | Class | Mobile | Desktop | Weight | Context |
|-------|-------|--------|---------|--------|---------|
| H1 (Hero) | `text-4xl lg:text-5xl` | 36px | 48px | 700 | Landing page hero |
| H1 (Page) | `text-3xl lg:text-4xl` | 30px | 36px | 700 | Internal pages |
| H2 | `text-2xl lg:text-3xl` | 24px | 30px | 700 | Section headings |
| H3 | `text-xl lg:text-2xl` | 20px | 24px | 600 | Subsections |
| H4 | `text-lg` | 18px | 18px | 600 | Card titles |

### Body Text

| Style | Class | Size | Weight | Usage |
|-------|-------|------|--------|-------|
| Lead | `text-xl` | 20px | 400 | Introductory paragraphs |
| Body | `text-base` | 16px | 400 | Main content |
| Small | `text-sm` | 14px | 400 | Secondary text, metadata |
| Caption | `text-xs` | 12px | 400 | Image captions, footnotes |

### UI Elements

| Element | Class | Size | Weight |
|---------|-------|------|--------|
| Button | `text-sm` | 14px | 500 |
| Form Label | `text-sm` | 14px | 500 |
| Badge | `text-xs` | 12px | 500 |
| Link | `text-base` | 16px | 500 |

## Line Height

| Token | Value | Application |
|-------|-------|-------------|
| Tight | 1.25 | Large headings |
| Snug | 1.375 | Medium headings |
| Normal | 1.5 | Body text |
| Relaxed | 1.625 | Long-form content |
| Loose | 2 | Increased spacing |

## Examples

Section heading:
```tsx
<h2 className="text-2xl lg:text-3xl font-bold text-gray-900">
  Áreas de Pesquisa
</h2>
```

Card title:
```tsx
<h3 className="text-lg font-semibold text-gray-900">
  Dr. Nome do Pesquisador
</h3>
<p className="text-sm text-gray-600">
  Professor Associado
</p>
```

List item:
```tsx
<h3 className="text-base font-semibold text-gray-900 leading-tight">
  Título da Publicação
</h3>
<p className="text-xs text-gray-500">
  Autores et al. (2024)
</p>
```

## Usage Notes

- Use consistent heading hierarchy (don't skip levels)
- Headings: 600-700 weight
- Body: 400 weight  
- UI elements: 500 weight
- All headings responsive via `lg:` breakpoint
- Min body text: 16px (WCAG AA)

## Implementation

Google Fonts:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Rethink+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
```

CSS:
```css
body {
  font-family: 'Rethink Sans', system-ui, -apple-system, 
               BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
```

Notes:
- `font-display: swap` prevents FOIT
- Preconnect improves load time
- System fonts as fallback
