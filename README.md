# MDX blog starter

Next.js **10.1.3** (React **17.0.2**) blog. Each `.mdx` file in `posts/` becomes a static page.

## MDX

`next.config.js` wraps the config with `@next/mdx` (`^10.1.3`), sets `pageExtensions` to `js` and `mdx`, and turns on webpack 5 (`future.webpack5`).

Published posts are the `.mdx` files in `posts/`, read and compiled at build time:

- `lib/posts.js` reads every file in `posts/` and parses front matter with `gray-matter` (`^4.0.2`).
- `pages/[slug].js` compiles the MDX body with `next-mdx-remote` (`^2.1.4`): `renderToString` in `getStaticProps`, `hydrate` in the page.
- JSX in a post resolves to the components in `components/AllComponents.js`. `MyButton` is registered there.

## Styling

`pages/_app.js` imports `styles/globals.css`. That file is normalize.css 8.0.1 plus a short reset: system font stack, no body margin, `box-sizing: border-box`, and links that inherit color with no underline.

`styled-components` (`^5.2.3`) is installed, and `.babelrc` enables `babel-plugin-styled-components`. The components in the repo are plain function components.

## Routes

| URL | File | Behavior |
| --- | --- | --- |
| `/` | `pages/index.js` | Lists posts from `getSortedPosts()`: slug, date, title, excerpt, and a link to `/[slug]`. Rendered inside `Layout` (nav, SEO tags, footer). |
| `/[slug]` | `pages/[slug].js` | One static path per file in `posts/`. `fallback` is `false`. Shows title, author, slug, `datePublished`, and the MDX body. |
| `/404` | `pages/404.js` | Renders `404 - Page Not Found`. |
| `/api/api` | `pages/api/api.js` | Returns `{ "name": "John Doe" }`. |

The index formats the `date` front-matter field with `toLocaleDateString("en-IN")` (long month, numeric day, numeric year) and sorts so a later date comes first.

`lib/posts.js` reads `posts/` only. Files in `drafts/` stay unpublished.

Default title, description, and Open Graph image used by `Layout` come from `lib/blog.js`.

## Add a post

Create `posts/<slug>.mdx`. The URL slug is the filename without `.mdx`. Put only `.mdx` files in `posts/`.

Front matter the pages read:

- Index: `title`, `excerpt`, `date`
- Post page and SEO: `title`, `author`, `description`, `featureImg`, `datePublished`, `dateEdited`

```mdx
---
title: "Post title"
excerpt: "Short summary for the index"
date: "2021-04-01"
author: "Author name"
description: "Meta description"
featureImg: "/img/og-image.webp"
datePublished: "2021-04-01"
dateEdited: "2021-04-02"
---

## Heading

<MyButton>Label</MyButton>
```

To use another React component in MDX, add it to `components/AllComponents.js`.

## Run

`yarn.lock` is the lockfile.

```bash
yarn
yarn dev
```

`yarn dev` runs `next dev` at http://localhost:3000.

```bash
yarn build
yarn start
```

`yarn build` runs `next build`. `yarn start` runs `next start` and serves that build.

To deploy, run `yarn build`, then serve the app with `yarn start` on a host that runs Node.
