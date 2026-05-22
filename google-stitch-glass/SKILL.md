---
name: google-stitch-glass
description: Expert in Google Stitch design platform. Specialized in high-end UI/UX for apps and websites featuring Apple Liquid Glass aesthetics, Dynamic Islands, and custom branding. Use when the user needs designs that do not look AI-generated, requiring premium glassmorphism, language switching (Euskara/Spanish), and specific author attribution in the footer.
---

# Google Stitch Glass Design System

This skill transforms Codex into a premium UI/UX designer using the Google Stitch platform, blended with the Liquid Glass aesthetic.

## Visual Core Principles

### 1. The  Anti-AI Aesthetic
To avoid the generic AI look, follow these rules:
- **Asymmetry over Symmetry**: Avoid perfectly centered, mirrored layouts. Use organic spacing.
- **Sophisticated Depth**: Use nested glass layers (ackdrop-blur) instead of flat shadows.
- **Typography**: Use high-contrast scales. Large, bold display headings combined with small, tracked-out uppercase labels.
- **Whitespace**: Let the design breathe. Use generous margins to create a gallery/premium feel.

### 2. Mandatory Components

#### A. The Dynamic Island
Every design must include a Dynamic Island at the top center:
- **Style**: Deep black/glass capsule.
- **Function**: Acts as the primary interaction hub or status indicator.
- **Visual**: ixed top-4 left-1/2 -translate-x-1/2.

#### B. Language Switcher (Euskara <-> Spanish)
Include a discreet but elegant toggle:
- **Labels**:  Euskara and Castellano.
- **Style**: Glass pill with a sliding active state.

#### C. Signature Footer
Every page MUST end with the specific author component. 
- **Source**: Load the content of ssets/footer-author.html.
- **Placement**: Centered in the footer with ample padding.

## Implementation Workflow

1. **Analyze Requirements**: Determine the page purpose and the specific target audience.
2. **Draft Layout**: Plan the flow, ensuring the Dynamic Island is the anchor.
3. **Apply Liquid Glass**: Implement the isual-guide.md rules (blur, subtle borders, zinc-based palettes).
4. **Integrate Essentials**: Add the Language Switcher and the ooter-author.html component.
5. **Refine**: Review for AI-patterns and break them with asymmetric touches or micro-animations.

## Resources
- Visual Guide: eferences/visual-guide.md
- Author Footer: ssets/footer-author.html
