# How `Pick` and `Omit` Keep Your TypeScript Code DRY

## Introduction

Every large TypeScript project eventually accumulates a "master" interface — a type that represents a full entity with every property it could ever have. The problem comes when different parts of the application need slightly different shapes of that same entity. The naive solution is to copy-paste the interface and remove or add properties, creating duplicate types that slowly drift out of sync. TypeScript's `Pick` and `Omit` utility types solve this problem elegantly by letting you derive specialized types directly from a single source of truth.

---

## The DRY Principle and Type Duplication

DRY — Don't Repeat Yourself — means that every piece of knowledge should have a single, authoritative definition. When you duplicate an interface, you create two places that must be updated whenever the underlying entity changes. Miss one, and you have a bug.

```typescript
//  The duplicated approach — a maintenance nightmare
interface User {
  id: number;
  name: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
}

// Copied manually for the public API response — now two sources of truth
interface PublicUser {
  id: number;
  name: string;
  email: string;
  // passwordHash intentionally excluded, but easy to forget to sync future changes
}
```

---

## `Pick`: Select Only What You Need

`Pick<T, K>` creates a new type by selecting a subset of properties `K` from type `T`. It is ideal when you know exactly which fields a particular use case requires.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
}

// Select only the safe, public-facing fields
type PublicUser = Pick<User, "id" | "name" | "email">;

// Result:
// {
//   id: number;
//   name: string;
//   email: string;
// }

function getPublicProfile(user: User): PublicUser {
  return { id: user.id, name: user.name, email: user.email };
}
```

Now `PublicUser` is always derived from `User`. If you rename a property in `User`, TypeScript will immediately flag the broken `Pick` — no silent drift.

---

## `Omit`: Exclude What You Don't Want

`Omit<T, K>` is the inverse: it creates a new type by removing properties `K` from type `T`. It is ideal when you want most of an interface but need to drop a few fields.

```typescript
// Exclude only the sensitive field
type PublicUser = Omit<User, "passwordHash">;

// Result:
// {
//   id: number;
//   name: string;
//   email: string;
//   createdAt: Date;
// }
```

`Omit` is especially useful when a type has many fields you want to keep. Instead of listing twenty properties in a `Pick`, you list the one or two you want to remove.

---

## Combining Utility Types for Complex Slices

`Pick` and `Omit` compose naturally with each other and with other utility types.

```typescript
interface Article {
  id: number;
  title: string;
  body: string;
  authorId: number;
  publishedAt: Date | null;
  tags: string[];
}

// For the article creation form — no id or publishedAt yet
type CreateArticleInput = Omit<Article, "id" | "publishedAt">;

// For the article list view — only summary fields needed
type ArticleSummary = Pick<Article, "id" | "title" | "publishedAt" | "tags">;

// For an update operation — all fields optional except id
type UpdateArticleInput = Pick<Article, "id"> & Partial<Omit<Article, "id">>;
```

Each derived type stays in sync with `Article` automatically. Add a field to `Article` and it flows into every derived type without touching any of them individually.

---

## When to Reach for Each

| Utility | Best When                                        |
| ------- | ------------------------------------------------ |
| `Pick`  | You need a small subset of a large interface     |
| `Omit`  | You need most of an interface minus a few fields |
| Both    | You can layer them for precise control           |

A useful heuristic: if you're including fewer than half the properties, use `Pick`. If you're excluding fewer than half, use `Omit`.

---

## Conclusion

`Pick` and `Omit` are TypeScript's tools for creating "slices" of a master interface without duplication. By deriving specialized types from a single authoritative source, you ensure that changes propagate automatically and inconsistencies get caught at compile time. This is the DRY principle applied directly to your type system — and it makes large TypeScript codebases significantly easier to maintain.
