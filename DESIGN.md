# CRM con WhatsApp: chatbot y envíos masivos

## Mission
Create implementation-ready, token-driven UI guidance for CRM con WhatsApp: chatbot y envíos masivos that is optimized for consistency, accessibility, and fast delivery across content site.

## Brand
- Product/brand: CRM con WhatsApp: chatbot y envíos masivos
- URL: https://clientify.com/campana/crm-whatsapp?ctf_src=g&ctf_net=adwords&ctf_mt=e&ctf_grp=203336425131&ctf_ver=1&ctf_cam=23890034287&ctf_kw=automatizar+whatsapp+ventas&ctf_ad=813332955057&ctf_tgt=kwd-2470139524534&gad_source=1&gad_campaignid=23890034287&gbraid=0AAAAADIw2G57utE8Oe652NQkQNvbubTYe
- Audience: readers and knowledge seekers
- Product surface: content site

## Style Foundations
- Visual style: structured, tokenized, content-first
- Main font style: `font.family.primary=Plus Jakarta Sans`, `font.family.stack=Plus Jakarta Sans, system-ui`, `font.size.base=16px`, `font.weight.base=400`, `font.lineHeight.base=25.6px`
- Typography scale: `font.size.xs=12px`, `font.size.sm=12.5px`, `font.size.md=13px`, `font.size.lg=13.5px`, `font.size.xl=14px`, `font.size.2xl=15px`, `font.size.3xl=15.5px`, `font.size.4xl=16px`
- Color palette: `color.text.primary=#052451`, `color.text.secondary=#51607a`, `color.text.tertiary=#0c1c34`, `color.surface.muted=#ffffff`, `color.surface.base=#000000`, `color.surface.raised=#0067ee`, `color.surface.strong=#f2f7fe`, `color.border.strong=rgb(12, 28, 52) rgb(12, 28, 52) rgb(234, 241, 253)`
- Spacing scale: `space.1=5px`, `space.2=6px`, `space.3=8px`, `space.4=9px`, `space.5=10px`, `space.6=11px`, `space.7=12px`, `space.8=14px`
- Radius/shadow/motion tokens: `radius.xs=8px`, `radius.sm=12px`, `radius.md=16px`, `radius.lg=20px`, `radius.xl=50px`, `radius.2xl=999px`, `radius.step7=9999px` | `shadow.1=rgba(5, 36, 81, 0.08) 0px 2px 16px 0px`, `shadow.2=rgba(5, 36, 81, 0.2) 0px 18px 44px -28px`, `shadow.3=rgba(0, 103, 238, 0.42) 0px 34px 64px -30px` | `motion.duration.instant=150ms`, `motion.duration.fast=250ms`, `motion.duration.normal=300ms`, `motion.duration.slow=600ms`

## Accessibility
- Target: WCAG 2.2 AA
- Keyboard-first interactions required.
- Focus-visible rules required.
- Contrast constraints required.

## Writing Tone
Concise, confident, implementation-focused.

## Rules: Do
- Use semantic tokens, not raw hex values, in component guidance.
- Every component must define states for default, hover, focus-visible, active, disabled, loading, and error.
- Component behavior should specify responsive and edge-case handling.
- Interactive components must document keyboard, pointer, and touch behavior.
- Accessibility acceptance criteria must be testable in implementation.

## Rules: Don't
- Do not allow low-contrast text or hidden focus indicators.
- Do not introduce one-off spacing or typography exceptions.
- Do not use ambiguous labels or non-descriptive actions.
- Do not ship component guidance without explicit state rules.

## Guideline Authoring Workflow
1. Restate design intent in one sentence.
2. Define foundations and semantic tokens.
3. Define component anatomy, variants, interactions, and state behavior.
4. Add accessibility acceptance criteria with pass/fail checks.
5. Add anti-patterns, migration notes, and edge-case handling.
6. End with a QA checklist.

## Required Output Structure
- Context and goals.
- Design tokens and foundations.
- Component-level rules (anatomy, variants, states, responsive behavior).
- Accessibility requirements and testable acceptance criteria.
- Content and tone standards with examples.
- Anti-patterns and prohibited implementations.
- QA checklist.

## Component Rule Expectations
- Include keyboard, pointer, and touch behavior.
- Include spacing and typography token requirements.
- Include long-content, overflow, and empty-state handling.
- Include known page component density: buttons (20), cards (11), links (10), inputs (3), lists (3), navigation (1).


## Quality Gates
- Every non-negotiable rule must use "must".
- Every recommendation should use "should".
- Every accessibility rule must be testable in implementation.
- Teams should prefer system consistency over local visual exceptions.
