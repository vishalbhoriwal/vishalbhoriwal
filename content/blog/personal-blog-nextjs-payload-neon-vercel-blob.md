+++
title = "How to Build a Personal Blog with Next.js, Payload CMS, Neon Postgres, and Vercel Blob"
date = 2026-12-25
lastmod = 2026-12-25
draft = false
slug = "personal-blog-nextjs-payload-neon-vercel-blob"
description = "Build a full-stack blog with an admin dashboard, Postgres storage, and image uploads, all inside a single Next.js app deployed to Vercel."
tags = ["nextjs", "payload-cms", "postgres", "vercel", "tutorial"]
featured = false
author = "Vishal Bhoriwal"
+++

Building your own personal blog doesn't have to mean managing multiple services, setting up a complicated backend, or spending hours configuring infrastructure.

With **Next.js**, **Payload CMS**, **Neon Postgres**, and **Vercel Blob**, you can build a modern, full-stack blogging platform with a dedicated admin dashboard, a database for storing content, and cloud storage for images — all inside a single Next.js application.

In this tutorial, you'll build a clean two-page blog from scratch and deploy it to Vercel. By the end, you'll be able to write articles, save drafts, upload images, and publish posts without touching your code.

---

## What We're Building

Our blog has three main parts:

* **Homepage (`/`)** — Displays a short introduction and a list of published blog posts, sorted from newest to oldest.
* **Blog post page (`/posts/[slug]`)** — Displays an individual article with its rich-text content and images.
* **Admin dashboard (`/admin`)** — Lets you create, edit, save drafts, upload images, and publish articles.

---

## Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Next.js 16 (App Router)** | Builds and renders the frontend |
| **Payload CMS 3** | Provides the CMS, admin dashboard, and Local API |
| **Neon Postgres** | Stores blog posts and user data |
| **Vercel Blob** | Stores uploaded images and media |
| **Vercel** | Hosts and deploys the application |
| **Plain CSS** | Handles styling with zero extra dependencies |

Because Payload CMS 3 runs directly inside your Next.js app, your admin dashboard and public website share the same repository, runtime, and deployment workflow.

### How It Fits Together

1. **Next.js** handles the frontend and serves the public blog pages.
2. **Payload CMS** manages blog content, users, drafts, and publishing.
3. **Neon Postgres** stores structured application data.
4. **Vercel Blob** stores uploaded images.
5. **Vercel** handles deployment and hosting.

---

## Prerequisites

Make sure you have the following ready before starting:

* **Node.js 22** or newer
* **pnpm** package manager
* A **Vercel account** and the **Vercel CLI**
* Basic knowledge of **React** and **TypeScript**

Install the Vercel CLI and log in:

```bash
pnpm i -g vercel
vercel login
```

---

## Step 1: Create the Next.js and Payload CMS Project

Scaffold a new Payload project using the official CLI:

```bash
npx create-payload-app@latest personal-blog
```

When prompted:
* Choose the **Blank** template.
* Select **Vercel Postgres** as the database option.

*(Exact prompt wording may vary slightly depending on the installer version.)*

Navigate into your project directory:

```bash
cd personal-blog
```

---

## Step 2: Set Up Vercel, Neon Postgres, and Blob Storage

Use the Vercel CLI to provision your hosting project, database, and image storage:

```bash
vercel link --yes --project personal-blog

vercel integration add neon --name personal-blog-db

vercel blob create-store personal-blog-blob

vercel env add PAYLOAD_SECRET

vercel env pull .env.local
```

Here is what each command does:

1. **Link the project (`vercel link`)** — Connects your local folder to a Vercel project.
2. **Create a Neon database (`vercel integration add neon`)** — Provisions a Neon Postgres database and adds the `POSTGRES_URL` environment variable.
3. **Create Blob storage (`vercel blob create-store`)** — Provisions a Vercel Blob store and provides `BLOB_READ_WRITE_TOKEN`. *(If it isn't automatically connected, open your Vercel dashboard, go to the project's **Storage** tab, and connect it manually.)*
4. **Generate the Payload secret (`vercel env add PAYLOAD_SECRET`)** — Signs authentication sessions. You can generate a secure random value with:
   ```bash
   openssl rand -hex 32
   ```
5. **Pull environment variables (`vercel env pull .env.local`)** — Downloads your project's environment variables for local development.

> **Security note:** Never commit `.env.local` to GitHub or share its contents publicly. Ensure your `.gitignore` includes `.env*`. Also note that by default, local development and production share the same Neon database; for larger projects, create a separate Neon branch for development.

---

## Step 3: Configure Image Uploads with Vercel Blob

Vercel serverless functions don't provide persistent local disk storage, so we shouldn't store uploaded images on the filesystem. Instead, use Vercel Blob through Payload's official storage plugin.

Install the plugin (make sure the version matches your other `@payloadcms/*` packages):

```bash
pnpm add @payloadcms/storage-vercel-blob@3.97.0
```

Open `src/payload.config.ts`, import the plugin, and add it to your `plugins` array:

```ts
import { vercelBlobStorage } from '@payloadcms/storage-vercel-blob'

// Inside buildConfig({...})
plugins: [
  vercelBlobStorage({
    enabled: Boolean(process.env.BLOB_READ_WRITE_TOKEN),
    collections: { media: true },
    token: process.env.BLOB_READ_WRITE_TOKEN || '',
    clientUploads: true,
  }),
],
```

**Why `clientUploads: true` matters:** It lets the browser upload files directly to Vercel Blob instead of routing them through a serverless function, which avoids Vercel's 4.5 MB request-body limit.

---

## Step 4: Create the Posts Collection

Payload organizes content using **Collections**. Each collection defines a content type and automatically generates the database schema, admin UI, and API.

Create a `Posts` collection (for example, `src/collections/Posts.ts`) with four fields: `title`, `slug`, `publishedAt`, and `content`:

```ts
import type { CollectionConfig } from 'payload'
import { revalidatePath } from 'next/cache'

export const Posts: CollectionConfig = {
  slug: 'posts',
  access: {
    read: ({ req }) => {
      if (req.user) return true

      return {
        _status: { equals: 'published' },
      }
    },
  },
  versions: { drafts: true },
  hooks: {
    afterChange: [
      ({ doc }) => {
        revalidatePath('/')
        revalidatePath(`/posts/${doc.slug}`)
        return doc
      },
    ],
  },
  fields: [
    { name: 'title', type: 'text', required: true },
    {
      name: 'slug',
      type: 'text',
      required: true,
      unique: true,
      index: true,
    },
    { name: 'publishedAt', type: 'date' },
    { name: 'content', type: 'richText' },
  ],
}
```

Key pieces of this configuration:

* **Draft support (`versions: { drafts: true }`)** — Enables draft/published states and version history so you can work on articles privately.
* **Access control (`access.read`)** — Authenticated users can read all posts (including drafts), while public visitors can only read published posts.
* **Unique slugs** — Each post gets a unique URL-friendly slug (e.g., `my-first-blog-post`). You can also add a `beforeValidate` hook to auto-generate slugs from titles.
* **On-demand revalidation (`afterChange`)** — Automatically refreshes the homepage and post page whenever you publish or update content.

Register `Posts` in the `collections` array inside `src/payload.config.ts`, then regenerate types and the import map:

```bash
pnpm generate:types
pnpm generate:importmap
```

---

## Step 5: Build the Homepage and Blog Post Page

Next, create the two public-facing pages in the Next.js App Router.

### Homepage (`src/app/(frontend)/page.tsx`)

Because Payload runs inside Next.js, we can query published posts directly using the Local API:

```tsx
import Link from 'next/link'
import { getPayload } from 'payload'
import config from '@payload-config'

export default async function HomePage() {
  const payload = await getPayload({ config })

  const { docs: posts } = await payload.find({
    collection: 'posts',
    draft: false,
    where: {
      _status: { equals: 'published' },
    },
    sort: '-publishedAt',
    pagination: false,
  })

  return (
    <main>
      <h1>My Personal Blog</h1>
      <ul>
        {posts.map((post) => (
          <li key={post.id}>
            <Link href={`/posts/${post.slug}`}>{post.title}</Link>
          </li>
        ))}
      </ul>
    </main>
  )
}
```

### Individual Blog Post Page (`src/app/(frontend)/posts/[slug]/page.tsx`)

Use the dynamic `slug` route parameter to fetch and render a single article using Payload's `RichText` component:

```tsx
import { notFound } from 'next/navigation'
import { getPayload } from 'payload'
import { RichText } from '@payloadcms/richtext-lexical/react'
import config from '@payload-config'

export default async function PostPage({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  const payload = await getPayload({ config })

  const { docs } = await payload.find({
    collection: 'posts',
    draft: false,
    where: {
      slug: { equals: slug },
      _status: { equals: 'published' },
    },
    limit: 1,
  })

  const post = docs[0]
  if (!post) notFound()

  return (
    <article>
      <h1>{post.title}</h1>
      {post.content && <RichText data={post.content} />}
    </article>
  )
}
```

> **Note:** In current Next.js versions, `params` is a `Promise`, so make sure to `await` it. You can also export `generateStaticParams` to pre-build published post pages at deploy time.

---

## Step 6: Run Database Migrations for Production

While Payload can auto-sync schema changes in development, production should always use explicit migrations.

Create and apply the initial migration:

```bash
pnpm payload migrate:create initial
pnpm payload migrate
```

Commit the generated files inside `src/migrations/` to Git. Then update the `build` script in `package.json`:

```json
{
  "scripts": {
    "build": "payload migrate && next build"
  }
}
```

This ensures any pending database migrations run automatically before Next.js builds your app during deployment.

---

## Step 7: Deploy Your Blog to Vercel

Create a `vercel.json` file in your project root to explicitly specify the Next.js framework preset:

```json
{
  "framework": "nextjs"
}
```

Deploy to production:

```bash
vercel --prod
```

Once deployed, open `https://your-domain.com/admin`, create your first admin user, log in, and start publishing posts.

---

## Common Errors and How to Fix Them

| Error | Possible Cause | Solution |
| :--- | :--- | :--- |
| `No Output Directory named "public" found` | Incorrect Vercel framework preset | Add `vercel.json` with `"framework": "nextjs"` |
| Saved post doesn't appear | Post is still a draft | Change its status to **Published** and save |
| Images aren't loading | Missing Blob token | Connect Blob storage and pull environment variables |
| `relation "posts" does not exist` | Migration hasn't been applied | Create and run Payload migrations |
| Large image uploads fail | Serverless upload size limit | Enable `clientUploads: true` |
| Payload package errors | Mismatched package versions | Keep all `@payloadcms/*` packages on compatible versions |

---

## Frequently Asked Questions

### Is this blog free to host?
A small personal blog can often fit within the free tiers of Vercel Hobby, Neon, and Vercel Blob. Always check current pricing and usage limits before launching a production site.

### Can anyone create an account in the admin dashboard?
No. Payload only allows public account creation when zero users exist. Once your first admin account is created, additional users must be invited or created by an authenticated user.

### Why use Payload CMS instead of Markdown files?
Markdown files are great for simple developer blogs, while Payload adds a graphical content editor, draft/publishing workflows, image uploads, and user management without requiring code commits for every post.

### Why use Payload's Local API instead of its REST API?
The Local API lets Next.js Server Components talk directly to Payload inside the same process — avoiding extra HTTP overhead and giving you strongly typed responses.

---

## What's Next?

Once your blog is live, consider adding:

* **Cover images** — Add a dedicated `upload` field to every post.
* **Tags and categories** — Organize articles and let readers filter content.
* **RSS feed** — Add an `/rss.xml` route handler so readers can subscribe.
* **Open Graph images** — Generate preview images for social sharing.
* **Custom domain** — Connect your own domain in the Vercel dashboard.

---

## Final Thoughts

With Next.js handling the frontend, Payload CMS managing content, Neon providing Postgres, and Vercel Blob storing media, you get a clean full-stack architecture without maintaining separate services. Once configured, publishing a new article is as simple as logging into `/admin`, writing your post, and clicking **Publish**.


Thanks for reading!