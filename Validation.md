# Validation Middleware

Http-native includes a schema-agnostic validation middleware that works with any validation library (Zod, TypeBox, Yup, Joi, etc.).

## Basic Usage with Zod

```ts
import { createApp } from "@http-native/core";
import { validate } from "@http-native/core/validate";
import { z } from "zod";

const app = createApp();

const createUserSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  age: z.number().int().min(0).optional(),
});

app.post("/users", validate({ body: createUserSchema }), async (req, res) => {
  res.status(201).json(req.body);
});
```

## Validation Targets

You can validate different parts of the request:

```ts
validate({
  body: bodySchema,     // validate req.body
  query: querySchema,   // validate req.query
  params: paramsSchema, // validate req.params
})
```

### Validate Query Parameters

```ts
const searchSchema = z.object({
  q: z.string().min(1),
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
});

app.get("/search", validate({ query: searchSchema }), async (req, res) => {
  const { q, page, limit } = req.query;
  res.json({ query: q, page, limit });
});
```

### Validate Route Parameters

```ts
const paramSchema = z.object({
  id: z.coerce.number().int().positive(),
});

app.get("/users/:id", validate({ params: paramSchema }), async (req, res) => {
  res.json({ userId: req.params.id });
});
```

## Error Responses

When validation fails, the middleware responds with a `400` status:

```json
{
  "error": "Validation failed",
  "details": [
    {
      "path": ["email"],
      "message": "Invalid email"
    }
  ]
}
```

## Using Other Libraries

The `validate` middleware works with any library that implements `.parse()` or `.validateSync()` — including TypeBox, Yup, and Joi.
