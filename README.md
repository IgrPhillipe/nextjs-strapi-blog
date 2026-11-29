# Next.js Strapi Blog

Blog front end that reads posts, authors and categories from a Strapi REST API. It uses each Next.js rendering mode where it fits: static generation with revalidation for the home and post pages, and server-side rendering for category pages.

## Features
- Home page with a featured post, the post list and category tabs, statically generated and revalidated every 30 seconds
- Post pages by slug, pre-rendered with `getStaticPaths` (fallback enabled) and revalidated every 30 seconds
- Category pages rendered on each request, filtering posts by category name
- Strapi requests through an axios client with a bearer token, with sort, filter and populate parameters
- Responsive header and a custom 404 page
- Header unit tests with Jest and Testing Library, API mocks with MSW, and Storybook stories

## Tech Stack
- **Frontend:** Next.js 12 (Pages Router), React 18, TypeScript 5, Tailwind CSS 3
- **Backend:** Strapi REST API (external), axios
- **Testing:** Jest, Testing Library, MSW, Storybook 7
- **Tooling:** ESLint, Prettier, Yarn

## Getting Started

### Prerequisites
- Node.js, Yarn
- A running Strapi instance with `posts` and `categories` collections, and an API token

### Installation
```bash
git clone git@github.com:IgrPhillipe/nextjs-strapi-blog.git
cd nextjs-strapi-blog
yarn install
```

Create a `.env.local` file with the Strapi API URL and token:

```bash
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_API_TOKEN=
```

### Running
```bash
yarn dev
```

The app runs at http://localhost:3000. Other scripts:
- `yarn build` / `yarn start`: build and serve for production
- `yarn lint`: run ESLint
- `yarn test`: run Jest (`yarn test:watch` for watch mode)
- `yarn storybook` / `yarn build-storybook`: run Storybook on port 6006 or build it

## Project Structure
```text
src/
  pages/        Routes (home, post/[slug], category/[name], 404) and Strapi request functions in pages/api
  containers/   Home page container
  components/   Header, posts, tabs and page layout
  domain/       Strapi, post, author, category and cover types
  helpers/      Strapi filter formatting and URL helpers
  mocks/        MSW handlers and mock data
  stories/      Storybook stories
```

## Context
Built in April 2023.
