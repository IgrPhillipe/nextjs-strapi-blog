# Next.js Strapi Blog

Strapi blog front end with static generation, revalidation and server-side rendering.

## Features

- Featured post, post list and category tabs
- Static home and post pages, revalidated every 30 seconds
- Category pages rendered on each request
- Storybook stories

## Stack

- **Frontend:** Next.js 12, React 18, TypeScript 5, Tailwind CSS 3, axios
- **Testing:** Jest, Testing Library, MSW, Storybook 7
- **Tooling:** ESLint, Prettier

## Setup

Requires Node.js, Yarn and a Strapi instance with `posts` and `categories`.

```bash
git clone git@github.com:IgrPhillipe/nextjs-strapi-blog.git
cd nextjs-strapi-blog
yarn install
yarn dev
```

App: `http://localhost:3000`.

Variables in `.env.local`:

- `NEXT_PUBLIC_API_URL`: Strapi API URL
- `NEXT_PUBLIC_API_TOKEN`: Strapi API token

## Scripts

| Command | Description |
| --- | --- |
| `yarn test` | Unit tests |
| `yarn storybook` | Storybook on port 6006 |
