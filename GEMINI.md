# Project Overview

This project is the codebase for [roadmap.sh](https://roadmap.sh), a community-driven platform for developer roadmaps, best practices, and guides. It's built with [Astro](https://astro.build/), a web framework for building fast, content-focused websites. The frontend uses [React](https://react.dev/) and [Tailwind CSS](https://tailwindcss.com/) for styling.

The core of the project is the content, which is stored in the `public/roadmap-content` directory as JSON files. These files are then used to generate the interactive roadmaps on the website.

## Building and Running

### Prerequisites

*   Node.js
*   npm

### Development

To get the project running locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kamranahmedse/developer-roadmap.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd developer-roadmap
    ```
3.  **Install dependencies:**
    ```bash
    npm install
    ```
4.  **Start the development server:**
    ```bash
    npm run dev
    ```
    This will start the development server on [http://localhost:3000](http://localhost:3000).

### Building

To build the project for production, run the following command:

```bash
npm run build
```

This will create a `dist` directory with the production-ready files.

### Testing

The project uses [Playwright](https://playwright.dev/) for end-to-end testing. To run the tests, use the following command:

```bash
npm run test:e2e
```

## Development Conventions

### Code Style

The project uses [Prettier](https://prettier.io/) for code formatting. To format the code, run the following command:

```bash
npm run format
```

### Contribution

Contributions are welcome! Please refer to the [contribution docs](./contributing.md) for guidelines on how to contribute to the project.
