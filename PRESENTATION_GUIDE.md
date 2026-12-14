# AtelierParsine — Presentation Mastery Guide

Everything you need to answer questions about this project. Keep this open during the demo.
(For a French file-by-file walkthrough, see `CODE_WALKTHROUGH.md`.)

---

## 1. The 60-second pitch — memorize this

> "AtelierParsine is a full-stack bakery shop. The customer side is a React/Vite single-page app with
> an interactive catalogue: each tiramisu is drawn as a transparent tub and its layers are poured
> one by one from recipe data, then separated so you can read them. The box of choux opens to show
> the three fillings. Customers register, log in, add products to a per-user cart, and place an
> order. The API is Express, deployed as a Vercel serverless function, with Prisma talking to
> PostgreSQL on Neon. Checkout runs in one Prisma transaction so the stock and the order can never
> disagree. An admin area — deliberately not linked from the UI — manages products, stock, order
> statuses and photos. The whole app auto-deploys from `main` on Vercel."

**Originality sentence to finish with:**

> "The original part is not the cart itself: it's that the animations *explain the product*.
> The recipe is written once in the seed and reused by the catalogue, the product sheet and the
> assembly workshop."

---

## 2. One-sentence architecture

> The browser (React) sends HTTP requests with a JWT; Express validates, authorizes, queries
> PostgreSQL **through Prisma**, and returns JSON; React stores it in state and renders SVG/CSS animations.

```
React (Vite, SPA)                         Vercel
  ├─ Axios instance  ──Bearer JWT──▶  Express function (/api/index.js)
  │                                    ├─ middleware: helmet, cors, rate limit, JSON
  │                                    ├─ middleware: authenticate / requireAdmin
  │                                    ├─ routes: auth, products, cart, orders, images, admin
  │                                    └─ Prisma Client ──▶ PostgreSQL (Neon, pooled URL)
  └─ JSON ──▶ state ──▶ SVG/Motion animations
```

Two Vercel projects, both connected to the GitHub repo:

| Project | Root directory | Role | URL |
|---|---|---|---|
| `atelierparsine-web` | `client` | Front (Vite static) | https://atelierparsine-web.vercel.app |
| `atelierparsine-api` | `server` | API (Express serverless) | https://atelierparsine-api-two.vercel.app |

---

## 3. Stack — and the "why" to say out loud

| Layer | Technology | What to say |
|---|---|---|
| Front | React 18 + Vite 6 | Components are reusable (`ProductCard`, `Tub`, `ChouxBox`) and state updates re-render only what changed. Vite gives fast dev server and an optimized build. |
| Routing | React Router 6 | Client-side routes plus `ProtectedRoute` wrappers for `/commandes` and `/admin`. |
| Animation | Motion (motion/react) + Lenis | Motion drives `MotionValue`s for the tub (no React re-render per frame); Lenis adds smooth scroll. `reducedMotion="user"` respects OS settings. |
| HTTP client | Axios | **One** instance in `api.js`; a request interceptor adds the JWT everywhere, a response interceptor cleans up legacy text. |
| API | Express 4 | Simple REST with composable middleware (auth, Zod validation, errors). |
| ORM | Prisma 6 | Schema as a contract, typed queries, migrations, and protection against SQL injection. |
| Database | PostgreSQL on Neon | Relational data (users, carts, orders, stock); serverless with a pooled connection URL. |
| Hosting | Vercel | Static front + serverless API; preview deployments per branch; auto-deploy on push. |
| Security | bcryptjs, JWT, Zod, Helmet, rate-limit, CORS | Hashed passwords, signed tokens, validated input, safe headers, brute-force limit, allowed origins. |
| Local DB (optional) | Docker Compose | A local Postgres 16 container for development. |

Note: the project started with MySQL and was ported to PostgreSQL to fit Vercel/Neon. Application
queries stayed the same — only the Prisma provider and generated SQL changed.

---

## 4. Data model ( memorize the relationships )

| Model | Key fields | Relationship / point |
|---|---|---|
| `User` | `email @unique`, `passwordHash`, `role`, `resetTokenHash`, `resetTokenExpiresAt` | A user has **one** cart and many orders. Password never stored in clear. |
| `Product` | `slug @unique`, `price` (FCFA integer), `stock`, `archived`, `layers` (JSON text), `imageUrl` | `layers` holds the recipe for the animations. `stock = 0` drives the "Rupture de stock" badge. |
| `ProductImage` | `productId`, `mime`, `data Bytes` | Uploaded photo lives **in the database**, not on disk (serverless has no persistent filesystem). |
| `Cart` | `userId @unique` | 1:1 with user. Created together with the account. |
| `CartItem` | `cartId`, `productId`, `quantity`, `@@unique([cartId, productId])` | No duplicate lines for the same product. |
| `Order` | `userId`, `status`, `total`, `createdAt` | Status enum: PENDING → CONFIRMED → READY → DELIVERED / CANCELLED. No payment: starts PENDING. |
| `OrderItem` | `unitPrice`, `productName`, `quantity` | Price and name are **snapshotted** so old orders stay correct after admin edits. |

Enums: `Role`, `Category`, `Format`, `OrderStatus`. Enums prevent typos in the database.

**If asked "why JSON for `layers` instead of a table?"**
> The layer structure is specific to each product and rarely changes; React consumes the JSON
> directly to draw the tub. It is a simple, readable trade-off for a demo. If the data were
> queryable or heavily relational, a table would be better.

---

## 5. The customer journey — feature tour

| Step | What the user does | What happens technically |
|---|---|---|
| 1 | Opens `/` | `Welcome` renders; scroll progress drives `LiveTub` from empty → filled → exploded. Preloader once per session. |
| 2 | Clicks a product in `/catalogue` | `GET /api/products?category=&format=` with Prisma `where`; cards filter via `useMemo`; `ProductModal` opens. |
| 3 | Reads the layers | `serializeProduct` parses `layers` JSON; `Tub` computes geometry and animates `level`/`explode`. |
| 4 | Uses `/atelier` | Chooses flavour + format → resolves `tiramisu-<flavour>-<format>` → each click pours one layer via `animate(level, n+1)`. |
| 5 | Logs in | `POST /api/auth/login` → bcrypt compare → signed JWT stored in `localStorage` as `ap_token`. |
| 6 | Adds to cart | `POST /api/cart/items` with `upsert` + `quantity: { increment }`; navbar badge uses `cart.count`. |
| 7 | Checkout | `POST /api/orders` → single Prisma transaction (see below) → redirect to `/commandes`. |
| 8 | Views orders | `GET /api/orders` filtered by `userId` — another user's order is never visible. |
| 9 | "Forgot password" | Demo flow: a 15-minute token, hashed in DB, link displayed in the UI. |
| 10 | Admin (private) | Direct URL `/admin`; login with the private admin account; `ProtectedRoute admin` + `requireAdmin`. |

Admin capabilities: dashboard counters, product list (including archived), stock editing, out-of-stock
toggle, product editor with photo upload (resized in the browser to 1600 px), archiving instead of
deleting products that were already ordered, and order status changes.

---

## 6. Deep dives — the five things a teacher is most likely to probe

### 6.1 Authentication

- `POST /api/auth/register`: check email → bcrypt hash (12 rounds) → create user **and empty cart** in one call (`cart: { create: {} }`) → return JWT.
- `POST /api/auth/login`: `findUnique` + `comparePassword`. **Same error message** whether the email is unknown or the password is wrong, so accounts cannot be enumerated.
- `GET /api/auth/me`: on app load, if `ap_token` exists, React calls this to restore the session; invalid token → token is deleted.
- JWT payload: `{ sub: id, role, name }`, signed with `JWT_SECRET`, expires in **7 days**. The signature proves the client did not tamper with it.
- Logout: remove the token from `localStorage`, set user to `null`.

### 6.2 Authorization — 401 vs 403

- `authenticate`: reads `Authorization: Bearer …`, verifies the token, sets `req.user`, calls `next()`. No/invalid token → **401**.
- `requireAdmin`: checks `req.user.role === 'ADMIN'`. Wrong role → **403**.
- Front `ProtectedRoute admin` only *hides* the page. **Real security is the server middleware** — hiding a link is not access control.
- All cart/order/admin routers call `authenticate` once at router level (`router.use(...)`).

### 6.3 Cart

- One cart per user (`userId @unique`), created at registration, re-fetched whenever `user` changes.
- Adding uses `upsert` + `increment`, so adding the same product twice increases quantity instead of duplicating a row.
- `PUT .../items/:productId` with `quantity = 0` removes the line.
- `cartResponse` computes subtotal/total in JS and returns `count` for the navbar badge. **The real price is recomputed by the server at checkout** — the client total is never trusted.

### 6.4 Checkout — the transaction (most important)

`POST /api/orders` wraps everything in `prisma.$transaction(async (tx) => …)`:

1. Read the cart and its lines. Empty → 400.
2. For each line, re-read the product; reject archived products and insufficient stock → 409.
3. `updateMany({ where: { id, stock: { gte: quantity } }, data: { stock: { decrement: quantity } } })`.
   The condition inside `where` is **optimistic concurrency control**: if two customers buy the last
   pot simultaneously, only the first update matches; the second gets `count === 0` and aborts.
4. Snapshot `productName` and `unitPrice` into the order lines.
5. Create the order with its lines, then `deleteMany` the cart items.
6. Any thrown error rolls back **everything** — no half-decremented stock, no orphan order.

### 6.5 Password reset (bonus)

1. `crypto.randomBytes(32).toString('hex')` → 64-character token, valid 15 minutes.
2. Store only `SHA256(token)` + expiry in the user row — a database leak cannot reveal the live token.
3. Demo mode displays the link in the UI/console; a real system would email it and never return it in JSON.
4. `reset-password` looks up by hash **and** `expiresAt > now`, sets the new hash, then clears the reset fields (single-use token).
5. Admin accounts are protected: no link is returned unless the request includes the
   `x-admin-recovery-key` header matching `ADMIN_RECOVERY_KEY`. Otherwise anyone could take over the admin account. Owner recovery is therefore possible but not public.

### 6.6 Animations (the "wow" part)

- `Tub.jsx` draws the transparent tub in SVG. Two `MotionValue`s drive everything:
  - `level` (0…n): how much has been poured. `2.4` = two full layers plus part of the third.
  - `explode` (0…1): layers separate so they can be labelled.
- `tubGeometry(steps)` derives each layer's thickness and position from the recipe; `layerKinds.js`
  recognizes "boudoir", "cream", "drizzle", "crumbs" from the label in the seed. The same data is
  used in the catalogue, product sheet and workshop — written once, reused everywhere.
- Details (biscuit holes, crumbs, drizzle) are drawn once and revealed through an animated `clipPath`,
  so the material appears to be poured rather than sliding in.
- `Pour` draws what falls: piping bag for cream, bottle for drizzle, rain of crumbs, biscuits one by one.
- A seeded random generator (`lib/random.js`) makes the hand-made irregularity identical on every render.
- Values are `MotionValue`s → only SVG attributes change per frame, not the whole React tree.
- `ChouxBox` / `ChouCut`: six choux, click one → the hat lifts, filling is shown (salted caramel has a flowing centre).
- `PageShell` + `AnimatePresence mode="wait"` → a curtain between routes; `Preloader` plays once per session; custom cursor only on fine pointers.

### 6.7 Images

- Seed photos are static files in `client/public/images` (see `lib/media.js`).
- Photos uploaded from admin are compressed in the browser (`canvas`, max 1600 px, JPEG), sent as a
  data URL, stored in `ProductImage.data` (Bytes), and served by `GET /api/images/:id`.
- `imageUrl` becomes `/api/images/:id?v=<timestamp>` — the `?v=` busts the browser cache on every change.
- Why in the database? Vercel's serverless filesystem is read-only/ephemeral. A real production
  system would use object storage (S3, Vercel Blob).

---

## 7. Security decisions and honest trade-offs

Say the decision, the reason, **and** the limitation. Teachers love the limitation.

| Decision | Why | Limitation / what you'd do in real production |
|---|---|---|
| JWT in `localStorage` | Simple, works with a decoupled SPA | XSS can steal it. Use an `httpOnly` cookie + CSRF token. |
| Passwords bcrypt, 12 rounds | Slow hashing resists offline cracking | Cost per login; tune rounds or use Argon2. |
| Zod validation | Rejects bad payloads, strips unknown fields | Business rules still need explicit checks. |
| Helmet, CORS allowlist, rate limit | Baseline HTTP hygiene; only the real front can call the API | In serverless, the rate-limit store is per instance; use Redis/Upstash for a global limit. |
| Reset link in UI | Makes the bonus easy to demo | In production, send email, never return the token in JSON; admin is already protected by a recovery key. |
| Hidden admin link | Avoids exposing the admin area to clients | Hiding is **not** security; `requireAdmin` is the real barrier. |
| Transactional checkout | Consistency of stock and orders | High contention still needs retries. |
| Images in Postgres | No writable disk on serverless | Use blob/object storage for larger scale. |
| No payment provider | Keeps the demo focused | Orders stay `PENDING`; no real money is taken. |

---

## 8. Deployment facts

- Neon resource `atelierparsine-db` created through the Vercel Marketplace integration, connected to the API project.
- `DATABASE_URL` = pooled URL (runtime). `DIRECT_URL` = unpooled URL (migrations only).
- API env vars: `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, `CLIENT_URL`, `NODE_ENV`, `ADMIN_RECOVERY_KEY`.
- Front env var: `VITE_API_URL=https://atelierparsine-api-two.vercel.app` (baked into the build).
- Both projects linked to GitHub → **each push on `main` rebuilds front and API**; other branches produce preview deployments.
- `server/api/index.js` exports the Express app; Vercel calls it as a serverless function. `src/index.js` (`app.listen`) is only used locally.
- `server/vercel.json` rewrites every path to `/api/index`; `client/vercel.json` rewrites SPA routes to `index.html`.

Commands to know:

```bash
cd server && npm install
npx prisma generate
npx prisma migrate deploy      # apply migrations
ADMIN_PASSWORD='...' npm run seed
npm run dev                    # API on :5000
cd client && npm install && npm run dev   # front on :5173
docker compose up -d postgres  # optional local Postgres
```

---

## 9. Flash card — numbers to remember

| Fact | Value |
|---|---|
| Products | **7** (3 tiramisù 380 ml, 3 tiramisù 200 ml, 1 box of 6 choux) |
| Prices | 380 ml = **2000 FCFA**, 200 ml = **1200 FCFA**, choux box = **2000 FCFA** |
| Demo stock trick | **Choco Crunch 200 ml has stock 0 on purpose** → "Rupture de stock" |
| Accounts | 2 demo users (client public on login page, admin private) |
| bcrypt rounds | **12** · JWT lifetime **7 days** · reset token **15 minutes** |
| Auth rate limit | **25 requests / 15 min** |
| Body limits | 1 MB JSON, 6 MB for image upload |
| Photo resize | max **1600 px** in the browser |
| Serverless timeout | 30 s (`maxDuration`) |
| Front routes | `/`, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/catalogue`, `/atelier`, `/panier`, `/commandes`, `/admin` |

---

## 10. Likely questions → model answers

### General / stack

| Question | Answer |
|---|---|
| Why React? | Reusable components and reactive state; ideal for interactive cards and animations. |
| Why Vite? | Fast dev server and optimized production build. |
| Why Express? | Minimal REST framework with composable middleware. |
| Why Prisma instead of raw SQL? | Typed queries, readable schema, migrations, and SQL-injection protection. |
| Is Prisma a database? | No — it's an ORM; PostgreSQL/Neon is the database. |
| Why PostgreSQL/Neon? | Relational data (cart, orders, stock) and serverless hosting with pooled connections. |
| Why two Vercel projects? | The front is a static build; the API is a serverless function. Different root directories and build settings. |
| What was changed from the original idea? | Started with MySQL, ported to PostgreSQL for Vercel/Neon; same application queries. |

### Backend / database

| Question | Answer |
|---|---|
| How are unknown routes handled? | `notFound` returns JSON 404, then `errorHandler` catches all `next(err)`; in production it hides technical messages. |
| How do you avoid duplicated cart lines? | `@@unique([cartId, productId])` + `upsert`. |
| Why `upsert`? | It is idempotent: "update if present, create otherwise" — safe to retry. |
| Why snapshot price and name in `OrderItem`? | Changing a product later must not rewrite history / invoices. |
| How do you filter the catalogue? | Query params are translated into a Prisma `where` object (`category`, `format`, `search`). |
| What are migrations for? | Version-controlled schema changes; `prisma migrate deploy` in production. Never edit generated SQL by hand. |
| Why a single `PrismaClient` instance? | It manages the connection pool; one per request would exhaust the pool. |
| How do you serve uploaded photos? | Stored as bytes in `ProductImage`, served by `/api/images/:id`. |

### Auth / security

| Question | Answer |
|---|---|
| Auth vs authorization? | Auth = "who are you?" (JWT); authorization = "are you allowed?" (`requireAdmin`). |
| 401 vs 403? | 401 = not logged in / invalid token; 403 = logged in but insufficient role. |
| Where is the token? | `localStorage` key `ap_token`, injected by the Axios interceptor. |
| Why bcrypt? | Deliberately slow hash; a stolen database does not reveal passwords. |
| Why hash the reset token? | A DB leak cannot be used to reset accounts; only the hash is stored. |
| Can a client see another user's orders? | No — `GET /orders` filters by `req.user.id`; guessing an id still returns 404 on `GET /:id`. |
| How is brute force limited? | 25 auth requests per 15 minutes on `/api/auth`. |
| Is the admin area secure? | Yes: server-side `requireAdmin` returns 403. The link is also hidden from the UI, but that is only presentation. |
| Can anyone reset the admin password? | No. Admin reset requires the `ADMIN_RECOVERY_KEY` header; otherwise the response is neutral. |
| Why CORS allowlist? | Only the real front origin (and localhost in dev) may call the API from a browser. |

### Frontend / animations

| Question | Answer |
|---|---|
| How does the login page work? | Controlled inputs; `AuthContext.login` stores the token, then `navigate` to `/catalogue` or `/admin`. |
| What does `ProtectedRoute` do? | While loading → monogram; no user → `/login`; wrong role → `/catalogue`. |
| How is the cart kept in sync? | `CartContext` reloads `GET /cart` whenever `user` changes; checkout empties local state. |
| Why one Axios instance? | Token injection and error/text cleanup live in one place, not in every page. |
| How does the tiramisu animation work? | `level` controls how much is poured; `explode` separates the layers; both are `MotionValue`s, so no React re-render per frame. |
| Where do the recipes come from? | The `layers` JSON in `seed.js`; the same data drives catalogue, product sheet and workshop. |
| Why seeded randomness? | The "hand-made" irregular shapes must be identical on every render. |
| What if the user prefers reduced motion? | `MotionConfig reducedMotion="user"` and a CSS media query respect the OS setting. |
| How does `/atelier` choose a product? | It builds the slug `tiramisu-<flavour>-<format>` from the selections. |
| Why is `stock === 0` special? | The card shows "Rupture de stock" and disables the button; the API rejects the add too. |

### Deployment

| Question | Answer |
|---|---|
| How is the API deployed? | `api/index.js` exports Express as a Vercel serverless function; `vercel.json` rewrites all paths to it. |
| Why the pooled Neon URL? | Serverless creates many short-lived connections; pooling avoids exhausting Postgres connections. |
| Does every push deploy? | Yes — both projects are linked to `main` on GitHub. Branches get preview URLs. |
| How do you run it locally? | Local Postgres via Docker, `prisma migrate deploy`, `seed`, then `npm run dev` in `server` and `client`. |
| What happens if the DB is down? | API calls fail; the front can still render, but catalogue/cart requests return errors. |

---

## 11. Live demo script (15 minutes)

Say the **bold** line, then click.

1. **"Here is the bakery's storefront."** Open `https://atelierparsine-web.vercel.app`. Scroll: the tub fills layer by layer, then the layers separate with their labels.
2. **"Only one recipe source feeds every view."** Go to `/catalogue`, open the Oreo 380 ml: the same layers pour again in the modal; hover a layer to highlight its label.
3. **"Out of stock is data-driven."** Open Choco Crunch 200 ml → badge "Rupture de stock", button disabled.
4. **"The choux are interactive too."** Open the box, click the choux, show vanilla / salted caramel / chocolate.
5. **"Clients can build their own tiramisu."** `/atelier` → choose flavour and format → click through the layers → watch the ml gauge → add to cart.
6. **"Accounts and carts are server-side."** Log in with the public client demo account; add items; show the navbar badge; go to `/panier` and change quantities.
7. **"Checkout is atomic."** Place the order → `/commandes` shows the status. Explain the transaction and the `stock >= quantity` condition.
8. **"The admin area exists but is private."** Log in with the private admin account, type `/admin` directly. Show stats, restock the out-of-stock product, change an order status.
9. **"Bonus: reset flow."** `/forgot-password` with the client account → link appears → set a new password → log back in. Mention the token is hashed and 15-minute, and that admin reset is protected.
10. **"Finally, deployment."** Show the URL, explain two Vercel projects + Neon, and that a push to `main` redeploys everything.

---

## 12. If you don't know the answer — safe phrases

- "Good question. The way it's implemented here is X; in a real production system I would Y."
- "Let me show you exactly where that lives in the code." (open the relevant file)
- "That part is a deliberate simplification for the demo — the trade-off is…"
- "I'd need to check the exact value, but the mechanism is…"

## 13. Common traps — don't say these

- ❌ "The admin is secure because there's no link." → the **server** role check makes it secure.
- ❌ "Storing the JWT in localStorage is best practice." → it's simple for a demo; httpOnly cookies are safer.
- ❌ "We process payments." → there is no payment provider; orders stay `PENDING`.
- ❌ "Prisma is our database." → Prisma is the ORM; PostgreSQL/Neon is the database.
- ❌ "Images are saved on Vercel's disk." → they are stored in Postgres / served by the API.
- ❌ "401 means forbidden." → 401 = unauthenticated; 403 = authenticated but forbidden.
- ❌ "The reset link is emailed." → in this demo it is displayed; an email would be needed in production.

---

**Final one-liner to close:**
> "The full loop is: React → Express → Prisma → PostgreSQL and back, with a single source of recipe
> data powering both the shop and the animations, and a transactional checkout that keeps stock coherent."
