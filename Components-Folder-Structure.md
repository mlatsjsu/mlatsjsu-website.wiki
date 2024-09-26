This folder structure should give you an idea of how components will be organized within the project. If you're tasked with building a component, then refer to this tree. Checkout the [`/components`](https://github.com/SJSUCSClub/course-scheduling-client/wiki#components) section of the wiki to understand how components are structured.

```
.
└── components/
    ├── atoms/
    │   ├── index.ts
    │   ├── btn/			// variants: primary | secondary
    │   │   ├── index.ts
    │   │   └── component.tsx
    │   ├── link-btn/			// variants: primary | secondary | ghost
    │   │   └── …
    │   ├── tag/
    │   ├── text-input/
    │   ├── textarea/
    │   ├── file-input/
    │   ├── tab/
    │   ├── card/
    │   ├── divider/
    │   ├── horizontal-line/
    │   └── vertical-line/
    ├── molecules/
    │   ├── index.ts
    │   ├── search-bar/			// uses text-input
    │   ├── filter-group/		// uses tag
    │   ├── tab-group/
    │   ├── comment-textarea/
    │   └── client/
    │       ├── index.ts
    │       ├── follow-btn/		// uses btn
    │       ├── user/			// uses follow-btn; variants: small | large
    │       ├── interactions/
    │       └── auth-btn/
    └── organisms/
        ├── index.ts
        ├── footer/
        ├── comment/
        └── client/
            ├── index.ts
            ├── navbar/
            ├── table/
            └── article-preview/	// variants: small | large; postId
```