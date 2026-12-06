## Scripts

The following scripts are available in the `package.json` file:

- `dev`: Starts the development server.
- `build`: Builds the project for production.
- `preview`: Previews the production build locally.
- `astro`: Runs Astro commands.

To run these scripts, use `pnpm run <script-name>`. Requires Node 24 (see `.node-version`).

## My Blog

This repository contains the source code for my personal blog. It showcases my projects, blog posts, and other content. Feel free to explore and get inspired!

## GitHub Workflow

This project uses GitHub Actions for continuous integration and deployment. The workflow files are located in the `.github/workflows` directory. The main workflow includes:

- Building the project on every push to the `main` branch.
- Type-checking with `astro check`.
- Deploying the site to GitHub Pages.
