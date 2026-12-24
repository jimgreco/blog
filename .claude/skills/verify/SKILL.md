---
name: verify
description: How to check a change to the blog (jim-greco.com) end to end. Use after any code change and before reporting work as done.
---

# Verify the blog (jim-greco.com)

Next.js 15 App Router on Amplify with DynamoDB, plus the Quick Post iPhone app in `ios/`. The public site is read by strangers; the admin is for one person.

## 1. Fast checks

```bash
npm ci --engine-strict --no-audit --no-fund
npm run lint
npm test
npx --no-install tsc --noEmit
ADMIN_EMAIL=owner@example.test npm run build
```


## 2. Run it

```bash
# DynamoDB Local on localhost:8000, with DYNAMODB_ENDPOINT=http://localhost:8000 in .env
npm run dev        # http://localhost:3000
```
Native: `xcodebuild test -project ios/QuickPost.xcodeproj -scheme QuickPost -destination 'platform=iOS Simulator,name=iPhone 17'` (the project is generated from `ios/project.yml`).


## 3. Exercise the change

- The home page and one post of each type: `/notes`, `/essays`, `/projects`, `/links`. A link post shows its external URL.
- Markdown renders correctly, including tables and code (remark-gfm).
- `/admin` redirects when signed out. Signed in, the editor's write and preview tabs work and an unpublished post is not visible on the public site.
- A cross-origin POST to a mutation route is refused.
- Check a phone width; most readers arrive on one.


## 4. Before you report done

- Lint, tests, typecheck and build pass.
- You read the changed page in a browser at desktop and phone widths.
- A push to `main` deploys the site and uploads Quick Post to TestFlight. Say so if the change should not ship yet.

If the session has no Xcode or simulator (a Linux cloud session), run every check above that does not need one and say plainly in your report that the native check was not run.
