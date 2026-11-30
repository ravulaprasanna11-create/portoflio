# Project memory

## Product intent & audience

- Personal developer portfolio for **Prasanna Ravula**
- Showcase projects (e.g., IntelliRide), education timeline, technical skills, and contact options
- Target audience: recruiters, potential collaborators, visitors evaluating technical background
- Goal: production-grade, portfolio-worthy presentation

## Brand personality & voice

- Cinematic and modern
- Dark editorial tone; confident and polished
- Professional but visually striking, not generic

## Visual design & UX direction

- Dark editorial aesthetic with cinematic feel
- Section-based layout: projects → education → skills → contact
- Interactive project showcases (IntelliRide highlighted)
- Contact form placed as the final section
- Fully responsive, mobile-adapted layouts
- Use Tailwind CSS classes, React hooks, Lucide React icons
- Prefer `@/` path alias for imports
- Avoid cookie-cutter templates; aim for beautiful, production-worthy UI

## Decisions, constraints & rationale

- Frontend-only contact form (no backend); submissions generate a pre-filled email draft via the user's Gmail address
- Contact form fields: name, email, message with required-field validation
- No extra UI/icon packages beyond the template default unless explicitly requested
- Build verified successful after contact form addition

## Open questions & assumptions

- Exact contact email address assumed available in existing project data
- Navigation structure and section ordering beyond "contact last" not yet confirmed
- Project content (full project list, education entries, skill set) details may evolve