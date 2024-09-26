This folder structure should give you an idea of how routing will work within the forum. If you're tasked with building a `page.tsx`, `layout.tsx`, `loading.tsx`, or `error.tsx`, refer to this tree. Also make sure to understand how error, loading, group, dynamic, and parallel routes work by [looking through the Next.JS docs](https://nextjs.org/docs/app/building-your-application/routing).

```
.
├── (forum-with-sidebar)/
│   ├── layout.tsx
│   ├── @side-bar/
│   │   ├── page.tsx
│   │   ├── loading.tsx
│   │   └── error.tsx
│   ├── profile/
│   │   └── [id]/
│   │       ├── layout.tsx
│   │       ├── page.tsx
│   │       ├── loading.tsx
│   │       ├── @profile/
│   │       │   ├── page.tsx
│   │       │   ├── loading.tsx
│   │       │   └── error.tsx
│   │       └── follows/
│   │           ├── page.tsx
│   │           └── loading.tsx
│   └── forum/
│       ├── page.tsx
│       └── loading.tsx
└── forum/
    └── [id]/
        ├── layout.tsx
        ├── page.tsx
        ├── loading.tsx
        ├── edit/
        │   └── page.tsx
        └── @comments/
            ├── page.tsx
            ├── error.tsx
            └── loading.tsx
```