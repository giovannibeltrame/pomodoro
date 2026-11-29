# Quadrantic Pomodoro

A minimalist web app for phone, tablet and desktop that runs Pomodoro cycles. Every focus block is tagged with an Eisenhower quadrant, a role and an optional intention. Today's blocks and breaks are listed in a side panel, or in a sheet on a smaller screen. All data stays in the browser.

Live at https://giovannibeltrame.github.io/pomodoro/.

- Requirements: [issue #3](https://github.com/giovannibeltrame/pomodoro/issues/3)
- Stack decision: [ADR 0001](docs/adr/0001-frontend-stack.md)
- Design: the approved screens are in the Stitch project "Quadrantic Pomodoro". The tokens and component rules are in [`DESIGN.md`](DESIGN.md).

## Why I built it

I built it for my own use: to get more done, and to procrastinate and drift less. The Pomodoro technique keeps me focused, but it says nothing about what deserves that focus. Stephen Covey's method does: sort work by urgency and importance into four quadrants, and plan it around the roles you play. Quadrantic Pomodoro blends the two, so every focus block records which quadrant and which role it served.

## Built with

The app:

- [Preact](https://preactjs.com/) with [`@preact/signals`](https://github.com/preactjs/signals), in strict TypeScript
- [Vite](https://vite.dev/) to build, [Tailwind CSS](https://tailwindcss.com/) to style
- [Vitest](https://vitest.dev/) with Testing Library to test; ESLint and Prettier to lint
- Geist and JetBrains Mono fonts, bundled through Fontsource
- [mise](https://mise.jdx.dev/) to pin Node and pnpm
- GitHub Actions for CI, GitHub Pages for hosting

The way it was made:

- [Stitch](https://stitch.withgoogle.com/) to design and approve the screens
- [Claude Code](https://claude.com/claude-code) to write and review the code, and to drive the app in Chrome to check each change
- [ralph-tui](https://github.com/subsy/ralph-tui) with [beads](https://github.com/gastownhall/beads) to run the user stories unattended, one fresh agent per story
- [the-cook](https://github.com/lmarqs/the-cook) to render the shared `.agents/` layout into each agent harness's settings and permissions
