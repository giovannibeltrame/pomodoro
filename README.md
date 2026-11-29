# Quadrantic Pomodoro

A minimalist web app for phone, tablet and desktop that runs Pomodoro cycles. Every focus block is tagged with an Eisenhower quadrant, a role and an optional intention. Today's blocks and breaks are listed in a side panel, or in a sheet on a smaller screen. All data stays in the browser.

Live at https://giovannibeltrame.github.io/pomodoro/.

- Requirements: [issue #3](https://github.com/giovannibeltrame/pomodoro/issues/3)
- Stack decision: [ADR 0001](docs/adr/0001-frontend-stack.md)
- Design: the approved screens are in the Stitch project "Quadrantic Pomodoro". The tokens and component rules are in [`DESIGN.md`](DESIGN.md).

## Why I built it

I built it for my own use, to get more done and to procrastinate and drift less. Pomodoro gives me timed focus blocks and leaves the choice of what to work on to me. Stephen Covey's method helps with that choice: sort work by urgency and importance into four quadrants, and plan it around the roles you play. I blended the two, so I tag each focus block with the quadrant and the role it serves.

## Built with

The app runs on:

- [Preact](https://preactjs.com/) with [`@preact/signals`](https://github.com/preactjs/signals), in strict TypeScript
- [Vite](https://vite.dev/) to build, [Tailwind CSS](https://tailwindcss.com/) to style
- [Vitest](https://vitest.dev/) with Testing Library to test; ESLint and Prettier to lint
- Geist and JetBrains Mono fonts, bundled through Fontsource
- [mise](https://mise.jdx.dev/) to pin Node and pnpm
- GitHub Actions for CI, GitHub Pages for hosting

To make it, I used:

- [Stitch](https://stitch.withgoogle.com/) to design and approve the screens
- [Claude Code](https://claude.com/claude-code) to write and review the code, and to drive the app in Chrome to check each change
- [ralph-tui](https://github.com/subsy/ralph-tui) with [beads](https://github.com/gastownhall/beads) to run the user stories unattended, one fresh agent per story
- [the-cook](https://github.com/lmarqs/the-cook) to render the shared `.agents/` layout into each agent harness's settings and permissions

## References

- CIRILLO, Francesco. _The Pomodoro Technique_. New York: Currency, 2018. ISBN 978-1-5247-6070-0.
- COVEY, Stephen R. _The 7 Habits of Highly Effective People_. New York: Simon & Schuster, 1989. ISBN 0-671-66398-4.
