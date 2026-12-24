# Threat model: the blog

Draft from `CLAUDE.md`. Jim owns the "accepted" list; correct it.

## What is worth protecting

1. The ability to publish as Jim. Defacement or a false post under his name is the main harm.
2. Unpublished drafts.
3. `NEXTAUTH_SECRET`, the Google OAuth secret, and the Amplify role's DynamoDB access.

## Who can do what

- **Anyone:** read published posts.
- **The admin** (`ADMIN_EMAIL`): create, edit, publish and delete, from the browser or from Quick Post.
- **Nobody else** has an account.

## Threats we defend against

- A non-admin Google account signing in: the `signIn` callback allows only `ADMIN_EMAIL`, and `middleware.ts` protects `/admin/*`.
- Cross-site request forgery on mutations: `lib/mutation-guard.ts` requires a same-origin check for cookie sessions (`"browser"`).
- A forged app request: the `"app"` path requires a Google ID bearer token verified for the owner and the configured iOS client id (`lib/app-token.ts`).
- Drafts leaking through list pages, feeds or direct slugs: unpublished posts are filtered server-side.
- Script injection through post content: Markdown is rendered with react-markdown; do not enable raw HTML.
- The Amplify role doing more than it needs: it has item-level access to the `BlogPosts` table only.

## Accepted, by decision

- Everything published is public and may be scraped.
- The site sits behind a Cloudflare Worker that proxies to Amplify; Cloudflare sees all traffic.
- No rate limiting beyond what Cloudflare and Amplify provide.
- The repository is public.

## Rules for changes

- Every route that writes calls `authorize(req)`.
- `type` is a DynamoDB reserved word; always alias it with `ExpressionAttributeNames`.
- Do not add a second admin or a reader login without revisiting this file.
