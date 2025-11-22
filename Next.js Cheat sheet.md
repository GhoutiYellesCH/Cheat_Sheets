---
tags:
  - framwork
  - web2
  - webdev
  - frontend
  - javascript
  - typescript
---
# ▲ Next.js Cheat Sheet (JS + TS)

---

## 📌 1. Project Setup

```bash
# Create Next.js app
npx create-next-app myapp

# With TypeScript
npx create-next-app myapp --typescript
```

---

## 📌 2. Pages (Pages Router)

```jsx
// pages/index.js
export default function Home() {
  return <h1>Hello Next.js</h1>;
}

// pages/index.tsx
import { NextPage } from "next";

const Home: NextPage = () => <h1>Hello Next.js (TS)</h1>;
export default Home;
```

---

## 📌 3. App Router (Next.js 13+)

```jsx
// app/page.js
export default function Page() {
  return <h1>Home Page</h1>;
}

// app/page.tsx
export default function Page(): JSX.Element {
  return <h1>Home Page (TS)</h1>;
}
```

---

## 📌 4. Dynamic Routes

```jsx
// pages/posts/[id].js
import { useRouter } from "next/router";
export default function Post() {
  const router = useRouter();
  return <p>Post ID: {router.query.id}</p>;
}

// pages/posts/[id].tsx
import { useRouter } from "next/router";
const Post = () => {
  const router = useRouter();
  return <p>Post ID: {router.query.id as string}</p>;
};
export default Post;
```

---

## 📌 5. API Routes

```jsx
// pages/api/hello.js
export default function handler(req, res) {
  res.status(200).json({ message: "Hello API" });
}

// pages/api/hello.ts
import { NextApiRequest, NextApiResponse } from "next";

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  res.status(200).json({ message: "Hello API (TS)" });
}
```

---

## 📌 6. Navigation (Link)

```jsx
// JS
import Link from "next/link";
<Link href="/about">About</Link>

// TS
<Link href="/about">About</Link>  {/* Same */}
```

---

## 📌 7. Data Fetching (Pages Router)

```jsx
// JS
export async function getStaticProps() {
  return { props: { time: new Date().toISOString() } };
}
export default function Page({ time }) {
  return <p>{time}</p>;
}

// TS
import { GetStaticProps, NextPage } from "next";

type Props = { time: string };
export const getStaticProps: GetStaticProps<Props> = async () => ({
  props: { time: new Date().toISOString() },
});
const Page: NextPage<Props> = ({ time }) => <p>{time}</p>;
export default Page;
```

---

## 📌 8. Data Fetching (App Router)

```jsx
// JS
// app/page.js
export default async function Page() {
  const res = await fetch("https://api.example.com/data");
  const data = await res.json();
  return <pre>{JSON.stringify(data)}</pre>;
}

// TS
// app/page.tsx
type Data = { id: number; name: string };

export default async function Page() {
  const res = await fetch("https://api.example.com/data");
  const data: Data[] = await res.json();
  return <pre>{JSON.stringify(data)}</pre>;
}
```

---

## 📌 9. Static & Dynamic Params (App Router)

```jsx
// JS - app/posts/[id]/page.js
export default function Page({ params }) {
  return <p>Post ID: {params.id}</p>;
}

// TS - app/posts/[id]/page.tsx
type Props = { params: { id: string } };
export default function Page({ params }: Props) {
  return <p>Post ID: {params.id}</p>;
}
```

---

## 📌 10. Layouts (App Router)

```jsx
// JS
// app/layout.js
export default function RootLayout({ children }) {
  return (
    <html>
      <body>{children}</body>
    </html>
  );
}

// TS
// app/layout.tsx
import { ReactNode } from "react";
export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html>
      <body>{children}</body>
    </html>
  );
}
```

---

## 📌 11. Metadata (App Router)

```jsx
// JS
export const metadata = { title: "My Page", description: "Demo" };

// TS
import { Metadata } from "next";
export const metadata: Metadata = {
  title: "My Page",
  description: "Demo",
};
```

---

## 📌 12. API Calls (Server vs Client)

```jsx
// JS Client Component
"use client";
import { useEffect, useState } from "react";

export default function ClientPage() {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetch("/api/hello").then(res => res.json()).then(setData);
  }, []);
  return <pre>{JSON.stringify(data)}</pre>;
}

// TS Client Component
"use client";
import { useEffect, useState } from "react";

type Data = { message: string };

export default function ClientPage() {
  const [data, setData] = useState<Data | null>(null);
  useEffect(() => {
    fetch("/api/hello").then(res => res.json()).then(setData);
  }, []);
  return <pre>{JSON.stringify(data)}</pre>;
}
```

---

## 📌 13. Middleware

```jsx
// JS - middleware.js
import { NextResponse } from "next/server";

export function middleware(req) {
  return NextResponse.redirect(new URL("/login", req.url));
}

// TS - middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(req: NextRequest) {
  return NextResponse.redirect(new URL("/login", req.url));
}
```

---

## 📌 14. Env Variables

```bash
# .env.local
NEXT_PUBLIC_API_URL=https://api.example.com
```

```jsx
// JS
console.log(process.env.NEXT_PUBLIC_API_URL);

// TS
const apiUrl: string | undefined = process.env.NEXT_PUBLIC_API_URL;
```

---

## 📌 15. Common Patterns

```jsx
// Loading UI (App Router)
export default function Loading() {
  return <p>Loading...</p>;
}

// Error Boundary
"use client";
export default function Error({ error, reset }) {
  return (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

---

⚡ Quick Rules for You:

- **Pages Router** = older, stable (still used in many tutorials).
    
- **App Router** = modern (React Server Components, layouts, streaming).
    
- In **TS**, always type `params`, `props`, `fetch` return types, and API handlers.
    

