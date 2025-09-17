## AI Coding Agent Instructions for developer-roadmap

### Project Overview
This repository powers [roadmap.sh](https://roadmap.sh), a platform for interactive developer roadmaps and best practices. Content is organized as modular roadmaps, each with topics, resources, and short descriptions. The "AI Agents" roadmap is a key example, with step-by-step guides and curated links for learning and building AI agents in 2025.

### Architecture & Key Components
- **Roadmap Content:**
	- Markdown files in `src/data/roadmaps/<roadmap>/content/` (e.g., `ai-agents`) hold topic explanations and resource links. Each topic is a node in the roadmap tree.
	- Roadmap metadata and schema are in `src/data/roadmaps/<roadmap>/<roadmap>.md`.
- **Scripts:**
	- Content generation and enrichment scripts are in `scripts/` (e.g., `editor-roadmap-content.ts`, `roadmap-tree-content.js`).
	- Scripts use OpenAI and other APIs to auto-generate topic summaries and validate structure.
- **Frontend:**
	- Built with Astro, React, and Tailwind CSS. See `astro.config.mjs` and `src/` for integrations.
- **Best Practices:**
	- Interactive best practices are in `public/best-practices/` and referenced in the UI.

### Developer Workflows
- **Local Development:**
	- Install dependencies: `pnpm install`
	- Start dev server: `pnpm dev` (Astro, port 3000)
	- Build for production: `pnpm build`
- **Content Generation:**
	- Use scripts in `scripts/` to generate or update roadmap topic content. Example: `tsx scripts/editor-roadmap-content.ts ai-agents`
	- Content files must follow the markdown style guide (see `contributing.md`).
- **Testing:**
	- End-to-end tests: `pnpm test:e2e` (uses Playwright, config in `playwright.config.ts`)
- **Formatting:**
	- Format codebase: `pnpm format` (uses Prettier)

### Project-Specific Conventions
- **Content Style:**
	- Each topic file starts with a heading, followed by a concise paragraph and a list of resource links (typed as `@official@`, `@article@`, etc.).
	- Maximum 8 links per topic. No GeeksforGeeks links.
	- Use simple, clear English. Avoid jargon and unnecessary complexity.
- **Scripts:**
	- Scripts expect environment variables (e.g., `OPENAI_API_KEY`).
	- Batch processing and error handling are built-in for API rate limits.
- **Roadmap Structure:**
	- Roadmap nodes are defined in scripts like `roadmap-tree-content.js` and mapped to markdown files by ID.
	- Editor-rendered roadmaps require the `renderer: editor` field in metadata.

### Integration Points
- **External APIs:**
	- OpenAI (for content generation)
	- Roadmap.sh API (for fetching roadmap JSON)
- **Frameworks:**
	- Astro, React, Tailwind CSS
	- Playwright (testing)

### Examples
- To add a new topic to a roadmap:
	1. Add a node in the roadmap tree (see `roadmap-tree-content.js`).
	2. Create a markdown file in the relevant `content/` directory, following the style guide.
	3. Run enrichment scripts to auto-generate or validate content.
- To update best practices:
	- Edit markdown files in `public/best-practices/` and reference them in the UI or roadmap links.

### References
- [Contribution Guidelines](../contributing.md)
- [Code of Conduct](../code_of_conduct.md)
- [Roadmap.sh](https://roadmap.sh)

---
If any section is unclear or missing, please provide feedback for further iteration.
