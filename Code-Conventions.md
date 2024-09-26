# Route Handlers

Here's a few things to keep in mind when writing route handlers:
- Make sure to wrap your code in try/catch blocks. 
- Use Zod for input validation (not shown below, refer to the [Zod documentation](https://zod.dev/)).

Here are examples of route handlers. These are from the [`app/api/whitelist` route](https://github.com/mlatsjsu/mlatsjsu-website/tree/main/app/api/spotlights).

## GET
```javascript
export async function GET() {
  try {
    const { rows } = await getSpotlights();
    return Response.json({ rows: rows.map(({ pos, ...rest }) => rest) });
  } catch (error) {
    if (error instanceof Error) {
      return Response.json({ error: error.message }, { status: 500 });
    }
    return Response.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

## POST
```javascript
export async function POST(req: Request) {
  try {
    const authorized = await isAuthorizedAdmin();

    if (!authorized) {
      throw new Error('Unauthorized');
    }

    const form = await req.formData();
    const title = form.get('title');
    const images = form.getAll('images');
    const urls = await Promise.all(
      images.map(async (base64Image) => {
        const img = await cloudinary.uploader.upload(base64Image as string);
        return img.secure_url;
      }),
    );
    const { rows } = await pool.query(
      `
        INSERT INTO spotlights (title, images) VALUES ($1, $2) RETURNING *;
      `,
      [title, urls],
    );
    return Response.json({ rows });
  } catch (error) {
    if (error instanceof Error && error.message === 'Unauthorized') {
      return Response.json({ error: error.message }, { status: 401 });
    }
    if (error instanceof Error) {
      return Response.json({ error: error.message }, { status: 500 });
    }
    return Response.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

## DELETE
```javascript
export async function DELETE(
  _req: Request,
  { params }: { params: { id: string } },
) {
  try {
    const authorized = await isAuthorizedAdmin();

    if (!authorized) {
      throw new Error('Unauthorized');
    }

    const id = params.id;
    const { rows } = await pool.query(
      `
        DELETE FROM spotlights WHERE id = $1 RETURNING *;
      `,
      [id],
    );
    const ids = rows[0].images.map((image: string) => {
      const public_id = image.split('/').pop()?.split('.')[0];
      return public_id;
    });
    await Promise.all(
      ids.forEach(async (id: string) => {
        await cloudinary.uploader.destroy(id);
      }),
    );
    return Response.json({ rows });
  } catch (error) {
    if (error instanceof Error && error.message === 'Unauthorized') {
      return Response.json({ error: error.message }, { status: 401 });
    }
    if (error instanceof Error) {
      return Response.json({ error: error.message }, { status: 500 });
    }
    return Response.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

## PATCH
```javascript
export async function PATCH(
  req: Request,
  { params }: { params: { id: string } },
) {
  try {
    const authorized = await isAuthorizedAdmin();

    if (!authorized) {
      throw new Error('Unauthorized');
    }

    const id = params.id;
    const { beforeId, afterId } = await req.json();
    const { rows } = await pool.query(
      `
        UPDATE spotlights
        SET pos = (
          SELECT
            CASE
              WHEN b.id IS NULL AND a.id IS NULL THEN s.pos -- If both are NULL, no change
              WHEN b.id IS NULL THEN a.pos / 2.0          -- Only afterId found
              WHEN a.id IS NULL THEN b.pos + 1.0          -- Only beforeId found
              ELSE (b.pos + a.pos) / 2.0                  -- Both ids found
            END
          FROM spotlights AS s
            LEFT JOIN spotlights AS b ON b.id = $2
            LEFT JOIN spotlights AS a ON a.id = $3
          WHERE s.id = $1
        )
        WHERE id = $1
        RETURNING *;
      `,
      [id, beforeId, afterId],
    );
    return Response.json({ rows });
  } catch (error) {
    if (error instanceof Error && error.message === 'Unauthorized') {
      return Response.json({ error: error.message }, { status: 401 });
    }
    if (error instanceof Error) {
      return Response.json({ error: error.message }, { status: 500 });
    }
    return Response.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```


# File Naming
Use `kebab-case` for file naming (e.g., `link-btn.tsx`).

# Variable Naming
Use `snake_case` for variable naming (e.g. `const my_var = ...`).

# Page, Layout, Loading, Error Exports
`page.tsx`
```javascript
export default function Page() {
  ...
}
```

`layout.tsx`
```javascript
export default function Layout() {
  ...
}
```

`loading.tsx`
```javascript
export default function Loading() {
  ...
}
```

`error.tsx`
```javascript
export default function Error() {
  ...
}
```

# Component
Create a directory in the atoms, molecules, or organisms folder with your component name (e.g., `my-component/`). Add these two files.

`component.tsx`
```javascript
interface Props {
  ...
}

export const MyComponent: React.FC<Props> = ({ ...props }) => {
  ...
};
```

`index.ts`
```javascript
export { MyComponent as default } from './component';
export * from './component';
```

Then make sure to export the directory in the `index.ts` of the parent directory.

```javascript
...
export * from './my-component';
```